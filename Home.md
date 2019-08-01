
#include "stdafx.h"
#include <amp.h>
#include <ppl.h>
#include "opencv2\opencv.hpp"
#include "../src/Pitch.h"

#if defined(_VCAM) || defined(_PITCHVIEWER)
#include "../Common/ConfigData.h"
#endif

CPitch g_cCurrentPitch;
PitchVector g_vGame;

int g_nZoneHigh = 1000;
int g_nZoneLow = 400;

// Math functions for Pitch - operate on Point4i
float innerProduct(Point4i v1, Point4i v2);
float innerProductNormal(Point4i v1, Point4i v2);
float innerProductNormal(Point4i p0, Point4i p1, Point4i p2);
float distance3Di(Point4i p1, Point4i p2);
int   ls2(int nSampleSize, double *x, double *y, double *coef);



CPitch::CPitch()
{
	Clear();
	m_nTimeCode = 0;
	m_sPitchData.pitch_zone_low = g_nZoneLow;
	m_sPitchData.pitch_zone_high = g_nZoneHigh;
	InitializeCriticalSectionAndSpinCount(&m_csTrace, 0x00000400);
}

CPitch::CPitch(int nZoneLow, int nZoneHigh)
{
	Clear();
	m_sPitchData.pitch_zone_low = nZoneLow;
	m_sPitchData.pitch_zone_high = nZoneHigh;
	m_nTimeCode = 0;
	InitializeCriticalSectionAndSpinCount(&m_csTrace, 0x00000400);
}

CPitch::~CPitch()
{
	m_vTrace.clear();
	m_vSmooth.clear();
	DeleteCriticalSection(&m_csTrace);
}

void CPitch::Clear()
{
	m_nPitchID = 0;
	m_nCount = 0;
	m_nStatus = PITCH_STATUS_READY;
	m_nPitchCompletionCode = PITCH_COMPLETION_NORMAL;
	m_nMissingCount = 0;
	m_vTrace.clear();
	m_vSmooth.clear();
	m_pLastPoint = { 0, -19400, 0 };

	m_bCall = false;
	m_bStrikeCalled = false;
	m_bLock = false;
	m_bInFlight = false;

	m_nTotalDCount =
	m_nTotalDDCount =
	m_nTotalDX =
	m_nTotalDY =
	m_nTotalDZ =
	m_nTotalDDX =
	m_nTotalDDY =
	m_nTotalDDZ = 0;

	m_nAvgDX = 
	m_nAvgDDX =
	m_nAvgDY = 
	m_nAvgDDY =
	m_nAvgDZ = 
	m_nAvgDDZ = 0.0;

	m_pYm216.y = -216;

	memset(&m_sPitchData, 0, sizeof(m_sPitchData));
	m_sPitchData.pitch_zone_low = g_nZoneLow;
	m_sPitchData.pitch_zone_high = g_nZoneHigh;
}

bool CPitch::AddPoint(int _x, int _y, int _z)
{
	return AddPoint(Point4i(_x, _y, _z, m_nTimeCode));
}

bool CPitch::AddPointWithTime(int _x, int _y, int _z, unsigned int nTime)
{
	return AddPoint(Point4i(_x, _y, _z, nTime));
}

bool CPitch::SetTrace()
{
	if (::TryEnterCriticalSection(&m_csTrace))
	{
		if (m_vSmooth.size() > 0)
		{
			m_nTraceCount = (int) m_vSmooth.size();
			for (int i = 0; i < m_nTraceCount; i++)
				m_cTrace[i] = m_vSmooth[i];
			m_bTraceDirty = true;
		}
		else if (m_nStatus > PITCH_STATUS_READY)
		{
			m_nTraceCount = (int) m_vTrace.size();
			for (int i = 0; i < m_nTraceCount; i++)
				m_cTrace[i] = m_vTrace[i];
			m_bTraceDirty = true;
		}
		else
		{
			m_nTraceCount = 0;
		}
		::LeaveCriticalSection(&m_csTrace);
		m_bTraceSetPending = false;
		return true;
	}
	m_bTraceSetPending = true;
	return false;
}

bool CPitch::GetTrace(int & count, Point4i * trace)
{
	bool ret = false;
	if (::TryEnterCriticalSection(&m_csTrace))
	{
		if (m_bTraceDirty)
		{
			count = m_nTraceCount;
			for (int i = 0; i < count; i++)
				trace[i] = m_cTrace[i];
			m_bTraceDirty = false;
			ret = true;
		}
		::LeaveCriticalSection(&m_csTrace);
	}
	return ret;
}

bool CPitch::AddPoint(Point4i pNew)
{
	bool ret = false;
	bool bGoodPoint = IsGoodPoint(pNew);
	if (bGoodPoint)
		pNew.flag = BALL_FLAG_FOUND;
	pNew.ip = 0.0;

	switch (m_nStatus)
	{
	case PITCH_STATUS_READY: // Ready for coef start of coef good pitch
		if (m_nCount == 0)
		{
			if (bGoodPoint)
			{
				AddToTrace(pNew);
				return true;
			}
		}
		else if (m_nCount == 1)
		{
			if (bGoodPoint)
			{
				if (IsValidSecondPoint(pNew))
					AddToTrace(pNew);
				else
					ClearAddToTrace(pNew);
				return true;
			}
			else
			{
				// For now....
				Clear();
				return false;
			}
		}
		else //if (m_nCount >= 2)
		{
			if (bGoodPoint)
			{
				if (IsValidNextPoint(pNew))
				{
					AddToTrace(pNew);
					if (m_vTrace.size() == 3)
						m_vTrace[0].ip = m_vTrace[1].ip = m_vTrace[2].ip;

					m_nTimeStarted = m_nTimeCode;
					m_cStartTime = CTime::GetCurrentTime();
					m_nStatus = PITCH_STATUS_INFLIGHT;
					SetTrace();
					return true;
				}
				else
				{
					int nTimeGap = m_nTimeCode - m_pLastPoint.t;
					if (nTimeGap == 1)
					{
						// give coef grace
					}
					else
					{
						ClearAddToTrace(pNew);
						return true;
					}
				}
			}
			else // Missing or Invalid
			{
				if ((m_nTimeCode - m_pLastPoint.t) == 1)
				{
					// give coef grace
				}
				else
				{
					Clear();
				}
			}
		}
		break;
	case PITCH_STATUS_INFLIGHT: // coef good pitch has started
	case PITCH_STATUS_LOCKED: // the current pitch is coef  lock solid pitch
		if (bGoodPoint)
		{
			if (IsValidNextPoint(pNew))
				AddToTrace(pNew);
			else if (pNew.y > m_pLastPoint.y)
			{
				pNew.flag = BALL_FLAG_FOUND | BALL_FLAG_OUT;
				AddToTrace(pNew);
			}
			else
			{
				Point4i pCalc;
				if (GetNextPoint(pCalc))
				{
					AddToTrace(pCalc);
				}
			}
		}
		else
		{
			Point4i pCalc;
			if (GetNextPoint(pCalc))
			{
				AddToTrace(pCalc);
			}
			else
			{
				if (pCalc.y > 1250)
				{
					pCalc.flag = BALL_FLAG_CALCULATED;
					pCalc.t = m_nTimeCode;
					AddToTrace(pCalc);
				}
			}
		}
		if ((pNew.y == 2000 && pNew.z == -1000) || CheckForLanding())
			StopFlight();
		SetTrace();
		break;
	case PITCH_STATUS_LANDED: // The pitch is now completed. waiting for the post processing
		Clear();
		break;
	}
	return ret;
}

void CPitch::AddToTrace(Point4i &p)
{ 
	m_vTrace.push_back(p); 
	m_pLastPoint = p; 
	m_nTimeCode = p.t;  
	m_nCount++; 

#ifndef _DCAM
	if (m_nStatus >= PITCH_STATUS_LOCKED && m_nCount > 5)
	{
		Smoothe();
	}
#endif
}

void CPitch::StopFlight()
{
	m_nTimePassed = m_nTimeCode;
	m_nTicks = (m_nTimePassed - m_nTimeStarted + 1) * 1001 / 60;
	m_nStatus = PITCH_STATUS_LANDED;
	PostPitchCompletionProcess();
}

void CPitch::CheckPoint()
{
	AddPoint(Point4i(0,0,-1000, m_nTimeCode));
	return;
}

int CPitch::GetLastPoint(int & _x, int & _y, int & _z)
{
	_x = m_pLastPoint.x;
	_y = m_pLastPoint.y;
	_z = m_pLastPoint.z;
	return m_nCount;
}

int CPitch::GetPointIndex(int & _x, int & _y, int & _z, int idx)
{
	if (idx >= 0 && idx < m_nCount)
	{
		_x = m_vTrace[idx].x;
		_y = m_vTrace[idx].y;
		_z = m_vTrace[idx].z;
	}
	return m_nCount;
}

bool CPitch::IsGoodPitch()
{
	if (m_nStatus == PITCH_STATUS_LANDED && m_vSmooth.size() > 20)
	{
		int nCountTrace = (int)m_vTrace.size();
		int nCalculateCount = 0;
		int nYellowCount = 0;
		int i;
		if (nCountTrace > 12 && m_vTrace[nCountTrace - 1].y > 350 && m_vTrace[0].y < -8000)
		{
			for (i = nCountTrace - 1; i >= 0; i--)
			{
				if (m_vTrace[i].flag & BALL_FLAG_CALCULATED) 
					if (++nCalculateCount > 2 || (i > 0 && (m_vTrace[i-1].flag & BALL_FLAG_CALCULATED))) 
						break;
				if (m_vTrace[i].ip > g_fIPNormal) 
					if (m_vTrace[i].y >= 0 ||++nYellowCount > 2 || (i > 0 && m_vTrace[i-1].ip > g_fIPNormal)) 
						break;

				if (i == 0)
					return true;
			}
			//return false;
		}
		//return false;
	}
	return false;
}

bool CPitch::HasFlightStarted()
{
	return m_nStatus >= PITCH_STATUS_INFLIGHT;
}

bool CPitch::GetNextPoint(Point4i & pNext)
{
	if (m_nStatus >= PITCH_STATUS_INFLIGHT && (m_nTimeCode - m_pLastPoint.t == 1 || m_nTimeCode == m_pLastPoint.t))
	{
		m_nCount = (int)m_vTrace.size();
		if (m_nCount >= 2)
		{
			if (m_nTotalDDCount > 2)
			{
				pNext.x = m_pLastPoint.x + (int)round((double)m_nTotalDX / m_nTotalDCount + (double)m_nTotalDDX / m_nTotalDDCount);
				pNext.y = m_pLastPoint.y + (int)round((double)m_nTotalDY / m_nTotalDCount + (double)m_nTotalDDY / m_nTotalDDCount);
				pNext.z = m_pLastPoint.z + (int)round((double)m_nTotalDZ / m_nTotalDCount + (double)m_nTotalDDY / m_nTotalDDCount);
			}
			else
			{
				Point4i *p1, *p2, *p3, *p4, *p5;
				int dx1, dy1, dz1, dx2, dy2, dz2, dx3, dy3, dz3, dx4, dy4, dz4;
				int ddx1, ddy1, ddz1, ddx2, ddy2, ddz2, ddx3, ddy3, ddz3;

				p1 = &m_vTrace[m_nCount - 1];
				p2 = &m_vTrace[m_nCount - 2];
				dx1 = p1->x - p2->x;
				dy1 = p1->y - p2->y;
				dz1 = p1->z - p2->z;

				if (m_nCount == 2)
				{
					pNext.x = p1->x + dx1;
					pNext.y = p1->y + dy1;
					pNext.z = p1->z + dz1;
				}
				else
				{
					p3 = &m_vTrace[m_nCount - 3];
					dx2 = p2->x - p3->x;
					dy2 = p2->y - p3->y;
					dz2 = p2->z - p3->z;
					ddx1 = dx1 - dx2;
					ddy1 = dy1 - dy2;
					ddz1 = dz1 - dz2;

					if (m_nCount == 3)
					{
						pNext.x = p1->x + dx1 + ddx1;
						pNext.y = p1->y + dy1 + ddy1;
						pNext.z = p1->z + dz1 + ddz1;
					}
					else
					{
						p4 = &m_vTrace[m_nCount - 4];
						dx3 = p3->x - p4->x;
						dy3 = p3->y - p4->y;
						dz3 = p3->z - p4->z;
						ddx2 = dx2 - dx3;
						ddy2 = dy2 - dy3;
						ddz2 = dz2 - dz3;
						if (m_nCount == 4)
						{
							pNext.x = p1->x + dx1 + (ddx1 + ddx2) / 2;
							pNext.y = p1->y + dy1 + (ddy1 + ddy2) / 2;
							pNext.z = p1->z + dz1 + (ddz1 + ddz2) / 2;
						}
						else
						{
							p5 = &m_vTrace[m_nCount - 5];
							dx4 = p4->x - p5->x;
							dy4 = p4->y - p5->y;
							dz4 = p4->z - p5->z;
							ddx3 = dx3 - dx4;
							ddy3 = dy3 - dy4;
							ddz3 = dz3 - dz4;
							{
								pNext.x = (int)round(p1->x + dx1 + (ddx1 + ddx2 + ddx3) / 3.0);
								pNext.y = (int)round(p1->y + dy1 + (ddy1 + ddy2 + ddy3) / 3.0);
								pNext.z = (int)round(p1->z + dz1 + (ddz1 + ddz2 + ddx3) / 3.0);
							}
						}
					}
				}
			}

			if (IsGoodPoint(pNext))
			{
				pNext.flag = BALL_FLAG_CALCULATED;
				pNext.t = m_nTimeCode;
				return true;
			}
		}
	}
	return false;
}

bool CPitch::CheckStrike()
{
	int nCount;
	bool bFound = false;
	if ((nCount = (int)m_vSmooth.size()) > 0)
	{
		bFound = true;
		if (!GetBallLocationAtY(-216, m_pYm216))
		{
			bFound = false;
			int idx = nCount - 1;
			while (idx >= 0 && m_vSmooth[idx].y > -216) idx--;
			if (idx >= 0 && m_vSmooth[idx].y < -216)
			{
				if (idx < nCount - 1 && m_vSmooth[idx + 1].y > -216)
				{
					int dy = m_vSmooth[idx + 1].y - m_vSmooth[idx].y;
					int dx = m_vSmooth[idx + 1].x - m_vSmooth[idx].x;
					int dz = m_vSmooth[idx + 1].z - m_vSmooth[idx].z;
					double ratio = (double)(-216-m_vSmooth[idx].y) / dy;
					m_pYm216.y = -216;
					m_pYm216.x = m_vSmooth[idx].x + (int)round(dx * ratio);
					m_pYm216.z = m_vSmooth[idx].z + (int)round(dz * ratio);
					bFound = true;
				}
			}
		}
	}
	else if (m_nStatus == PITCH_STATUS_LOCKED && m_nCount > 5)
	{
		int idx = m_nCount - 1;
		while (idx >= 0 && m_vTrace[idx].y > 0) idx--;
		if (idx >= 0 && m_vTrace[idx].y < -216)
		{
			if (idx < m_nCount - 1 && m_vTrace[idx + 1].y > -216)
			{
				int dy = m_vTrace[idx + 1].y - m_vTrace[idx].y;
				int dx = m_vTrace[idx + 1].x - m_vTrace[idx].x;
				int dz = m_vTrace[idx + 1].z - m_vTrace[idx].z;
				double ratio = (double)(-216-m_vTrace[idx].y) / dy;
				m_pYm216.y = -216;
				m_pYm216.x = m_vTrace[idx].x + (int)round(dx * ratio);
				m_pYm216.z = m_vTrace[idx].z + (int)round(dz * ratio);
				bFound = true;
			}
		}
	}

	if (bFound)
	{
		if (m_pYm216.x >= -295 && m_pYm216.x <= 295 &&
			m_pYm216.z >= m_sPitchData.pitch_zone_low && m_pYm216.z <= m_sPitchData.pitch_zone_high)
			m_bStrike = true;
		else
			m_bStrike = false;
		return true;
	}
	return false;
}

TCHAR * CPitch::GetString()
{
	m_cStr.Format(_T("%3u: %s (%3d~%3dkm/h) %d [%5d, %5d] %c (%c) %c"),
		m_nPitchID > 140000 ? m_nPitchID - 140000 : m_nPitchID,
		m_cStartTime.Format(_T("%m-%d %H:%M:%S")),
		m_sPitchData.pitch_speed_initial,
		m_sPitchData.pitch_speed_end,
		m_vTrace.size(),
		m_pYm216.x,
		m_pYm216.z,
		m_bStrike ? 'S' : 'B',
		m_bCall ? (m_bStrikeCalled ? 'S' : 'B') : '*',
		m_nPitchCompletionCode ? (m_nPitchCompletionCode == 1 ? 'H' : 'B') : '-');
	return m_cStr.GetBuffer();
}

bool CPitch::IsValidSecondPoint(Point4i & p)
{
	int gap = p.t - m_pLastPoint.t;
	if (gap == 0 || gap == 1)
	{
		int dx, dy, dz;
		dx = p.x - m_pLastPoint.x;
		dy = p.y - m_pLastPoint.y;
		dz = p.z - m_pLastPoint.z;
		if (dy > SPEED_LOW && dy < SPEED_HIGH &&
			dx > -100 && dx < 100 &&
			dz > -100 && dz < 100)
		{
			double dxdy = abs((double)dx / (double)dy);
			double dzdy = abs((double)dz / (double)dy);
			if (dxdy < 0.1 && dzdy < 0.3)
				return true;
		}
	}
	return false;
}

bool CPitch::IsValidNextPoint(Point4i & p)
{
	// called when ready to check for launch
	bool bValid = false;
	if (p.t == m_pLastPoint.t && m_nCount > 0)
	{
		m_vTrace.pop_back();
		m_nCount--;
		m_pLastPoint = m_vTrace[m_nCount - 1];
	}

	if (m_nCount >= 2)
	{
		double ip2;
		Point4i p2 = m_vTrace[m_nCount - 2];
		int dy1, dy2;
		int denom;
			
		denom = m_pLastPoint.t - p2.t;
		dy1 = m_pLastPoint.y - p2.y;
		if (denom > 1) dy1 /= denom;
		denom = (p.t - m_pLastPoint.t);
		dy2 = p.y - m_pLastPoint.y;
		if (denom > 1) dy2 /= denom;

		if (dy1 > SPEED_LOW && dy1 < SPEED_HIGH && dy2 > SPEED_LOW && dy2 < SPEED_HIGH &&
			dy2 < dy1 + 50 && dy2 + 100 > dy1)
		{
			p.ip = innerProductNormal(m_pLastPoint, p2, p);
			if (p.ip < g_fIPNormal)
			{
				// Update D and DD
				if (p.flag == BALL_FLAG_FOUND && m_pLastPoint.flag == BALL_FLAG_FOUND)
				{
					m_nTotalDCount++;
					m_nTotalDX += p.x - m_pLastPoint.x;
					m_nTotalDY += p.y - m_pLastPoint.y;
					m_nTotalDZ += p.z - m_pLastPoint.z;

					if (p2.flag == BALL_FLAG_FOUND)
					{
						m_nTotalDDCount++;
						m_nTotalDDX += p.x - m_pLastPoint.x - m_pLastPoint.x + p2.x;
						m_nTotalDDY += p.y - m_pLastPoint.y - m_pLastPoint.y + p2.y;
						m_nTotalDDZ += p.z - m_pLastPoint.z - m_pLastPoint.z + p2.z;
					}
				}

				bValid = true;
				if (m_nCount >= 3 && !m_bLock)
				{
					Point4i p3 = m_vTrace[m_nCount - 3];
					ip2 = innerProductNormal(p2, p3, m_pLastPoint);
					if (p.ip < g_fIPLock && p2.ip < g_fIPLock)
					{
						m_bLock = true;
						m_nStatus = PITCH_STATUS_LOCKED;
					}
				}

				if (m_pLastPoint.ip == 0.0 && p2.ip == 0.0)
				{
					p2.ip = m_pLastPoint.ip = p.ip;
				}
			}
			else if (m_nCount >= 3)
			{
				Point4i p3 = m_vTrace[m_nCount - 3];
				double ip = innerProductNormal(p2, p3, p);
				if (ip < g_fIPNormal)
					bValid = true;
			}
		}
	}
	return bValid;
}

bool CPitch::CheckForLanding()
{
	int nTimeGap = m_nTimeCode - m_pLastPoint.t + 1;

	// some easy ones...
	if (m_pLastPoint.z < 0)
	{
		// Bounce on ground
		m_nPitchCompletionCode = PITCH_COMPLETION_BOUNCE;
		return true;
	}

	if (m_vTrace.size() > 0 && (m_nTimeCode - m_vTrace[0].t) > 45)
		return true;

	// Hit
	if (m_pLastPoint.y > -500 && m_pLastPoint.y < 1000)
	{
		if (m_pLastPoint.flag == BALL_FLAG_FOUND && m_pLastPoint.ip > g_fIPNormal)
		{
			m_nPitchCompletionCode = PITCH_COMPLETION_HIT;
			m_vTrace[m_nCount-1].flag = BALL_FLAG_CALCULATED;
			return true;
		}
	}

	// Normal Completion
	{
		int speed = m_nTotalDDCount > 2 ?
			(int)round((double)m_nTotalDY / m_nTotalDCount + (double)m_nTotalDDY / m_nTotalDDCount)
			: (SPEED_HIGH + SPEED_LOW) / 2;
		if (speed < SPEED_LOW) speed = SPEED_LOW;
		else if (speed > SPEED_HIGH) speed = SPEED_HIGH;
		int nCount = (int)m_vTrace.size();
		if (m_pLastPoint.y + nTimeGap * speed > 1250 ||
			(nCount > 5 && m_vTrace[nCount-2].y + (nTimeGap+1) * speed > 1250))
		{
			// Bounce on ground
			if (m_pLastPoint.y > 0 || m_pLastPoint.ip < g_fIPNormal)
				m_nPitchCompletionCode = PITCH_COMPLETION_NORMAL;
			else
				m_nPitchCompletionCode = PITCH_COMPLETION_HIT;
			return true;
		}
	}

	if (m_nCount >= 3)
	{
		Point4i *p2 = &m_vTrace[m_nCount - 2];
		Point4i *p3 = &m_vTrace[m_nCount - 3];

		if (p2->z + p2->z - p3->z < 0 ||
			(nTimeGap > 0 && m_pLastPoint.z + m_pLastPoint.z - p2->z < 0))
		{
			// Bounce on ground
			m_nPitchCompletionCode = PITCH_COMPLETION_BOUNCE;
			return true;
		}
	}

	return false;
}

void CPitch::RemoveTrailingCalcPoints()
{
	int nCount = (int)m_vTrace.size();
	bool bCalcOnly = true;
	int idx = nCount - 1;

	while (m_vTrace[idx].y > 215.9 && idx > 0)
	{
		if (m_vTrace[idx].flag == BALL_FLAG_FOUND)
		{
			bCalcOnly = false;
			break;
		}
		idx--;
	}

	if (bCalcOnly)
	{
		idx = nCount - 1;
		while (idx > 0 && m_vTrace[idx].y > 0 && m_vTrace[idx].flag == BALL_FLAG_CALCULATED)
		{
			m_vTrace.pop_back();
			idx--;
		}
		m_nCount = (int)m_vTrace.size();

		idx = (int) m_vSmooth.size() - 1;
		while (idx > 0 && m_vSmooth[idx].y > 0)
		{
			m_vSmooth.pop_back();
			idx--;
		}
	}
}

int CPitch::PostPitchCompletionProcess()
{
	m_nStatus = PITCH_STATUS_LANDED;
	if (m_vTrace.size() < 5) return 0;

	int nDataCount = Smoothe();
	if (nDataCount > 18)
	{
		CheckStrike();
		RemoveTrailingCalcPoints();

		// Speed
		{
			double spd, spdH, spdL;
			double t0, tn;
			if (GetSpeed(spd, spdH, spdL))
			{
				m_sPitchData.pitch_speed = (int)round(spd);
				m_sPitchData.pitch_speed_initial = (int)round(spdH);
				m_sPitchData.pitch_speed_end = (int)round(spdL);

				if (GetTimeAtY(0, tn))
				{
					// speed at zone
					m_sPitchData.pitch_speed_zone_h = (int)round((coef[0][1] + 2.0 * coef[0][2] * tn) * 1000 * 216 / 1001);
					m_sPitchData.pitch_speed_zone_v = (int)round((coef[2][1] + 2.0 * coef[2][2] * tn) * 1000 * 216 / 1001);

					// break
					t0 = (tn - m_vSmooth[0].t) / 59.94;
					m_sPitchData.pitch_break_h = (int)round(coef[0][2] * t0 * t0 * 500);
					m_sPitchData.pitch_break_v = (int)round((coef[2][2] + 4900 / 59.94 / 59.94) * t0 * t0 * 500);
				}
			}
		}

		// Movement
		{
			int high, low, left, right;
			high = low = m_vSmooth[0].z;
			left = right = m_vSmooth[0].x;
			for (int i = 1; i < nDataCount - 1; i++)
			{
				if (m_vSmooth[i].z > high) high = m_vSmooth[i].z;
				if (m_vSmooth[i].z < low) low = m_vSmooth[i].z;
				if (m_vSmooth[i].x > right) right = m_vSmooth[i].x;
				if (m_vSmooth[i].x < left) left = m_vSmooth[i].x;

				m_sPitchData.pitch_movement_h = right - left;
				m_sPitchData.pitch_movement_v = high - low;
			}
		}

		// Rlease Point
		{
			m_sPitchData.pitch_release_height = m_vSmooth[0].z;
			m_sPitchData.pitch_release_extension = 18440 + m_vSmooth[0].y;
			m_sPitchData.pitch_release_width = m_vSmooth[0].x;
		}

		// Ball at zone
		{
			float x, y, z;
			if (GetBallLocationAtY(-216, x, y, z))
			{
				m_sPitchData.pitch_x = (int)round(x);
				m_sPitchData.pitch_y = (int)round(z);
			}
		}

		// Distance and duration
		if (m_vSmooth.size() > 18)
		{
			float dx, dy, dz;
			double t0, tn;
			if (GetBallLocationAtY(0, dx, dy, dz))
			{
				dx -= m_vSmooth[0].x;
				dy -= m_vSmooth[0].y;
				dz -= m_vSmooth[0].z;
				m_sPitchData.pitch_distance = (int)round(sqrtf(dx * dx + dy * dy + dz * dz));
			}
			t0 = m_vSmooth[0].t;
			if (GetTimeAtY(0, tn))
			{
				m_sPitchData.pitch_duration = (int)round((tn-t0) * 1001.0 / 60.0);
			}
		}
	}
	return nDataCount;
}

int CPitch::Smoothe(int nLevel)
{
	if (m_vSmooth.size() > 0) m_vSmooth.clear();

	// Least Square Method - 2nd degree polinomial
	// Prepare the data set quadruple of <time, x, y, z>
	double time[96];
	double p[3][96];
	int idx = 0;
	int nDataCount;

	for (int i = 0; i < m_nCount; i++)
	{
		if (m_vTrace[i].flag == BALL_FLAG_FOUND && m_vTrace[i].ip < g_fIPNormal)
		{
			time[idx] = (double)(m_vTrace[i].t - m_vTrace[0].t);
			p[0][idx] = (double)m_vTrace[i].x;
			p[1][idx] = (double)m_vTrace[i].y;
			p[2][idx] = (double)m_vTrace[i].z;
			if (++idx > 36) break;
		}
	}
	nDataCount = idx;
	if (nDataCount > 36)
		nDataCount = 36;

	// run LS for each x, y, and z
	concurrency::parallel_for(0, 3, [&](int cidx)
	{
		ls2(nDataCount, time, p[cidx], coef[cidx]);
	});


	// Reconstruct 
	// go back to time when y is greater than -16000
	idx = 0;
	double fY = coef[1][0];
	while (fY > -16000 && idx > -10)
	{
		idx--;
		fY = coef[1][0] + coef[1][1] * idx + coef[1][2] * idx * idx;
	}

	int t = 0;
	for (int i = idx; i < m_nCount + 10; i++)
	{
		Point4i p;
		
		// Set Clock
		//if (i < 0)
		//	p.t = m_vTrace[0].t - i;
		//else if (i >= m_nCount)
		//	p.t = m_vTrace[m_nCount - 1].t + i - m_nCount + 1;
		//else
		//	p.t = m_vTrace[i].t;
		p.t = i;

		p.flag = BALL_FLAG_CALCULATED;
		p.y = (int)round(coef[1][0] + coef[1][1] * i + coef[1][2] * i * i);
		if (p.y >= -216)
		{
			float x, y, z;
			if (GetBallLocationAtY(p.y, x, y, z))
			{
				p.x = (int)round(x);
				p.z = (int)round(z);
			}
			else
			{
				p.x = m_vTrace[i].x;
				p.y = m_vTrace[i].y;
			}
			i = m_nCount + 12;
		}
		// In Flight Pitch (VCam)
		else if (m_nStatus != PITCH_STATUS_LANDED && p.y >= m_vTrace[m_nCount - 1].y)
		{
			float x, y, z;
			p.y = m_vTrace[m_nCount - 1].y;
			if (GetBallLocationAtY(p.y, x, y, z))
			{
				p.x = (int)round(x);
				p.z = (int)round(z);
			}
			else
			{
				p.x = m_vTrace[m_nCount - 1].x;
				p.y = m_vTrace[m_nCount - 1].y;
			}
			i = m_nCount + 12;
		}
		else
		{
			p.x = (int)round(coef[0][0] + coef[0][1] * i + coef[0][2] * i * i);
			p.z = (int)round(coef[2][0] + coef[2][1] * i + coef[2][2] * i * i);
		}

		if (p.z < 0)	break;
		if (IsGoodPoint(p))
			m_vSmooth.push_back(p);
	}

	if ((nDataCount = (int)m_vSmooth.size()) < 5)
	{
		if (nDataCount > 0) m_vSmooth.clear();
		return 0;
	}
#if defined(_VCAM) || defined(_PITCHVIEWER)
	// Drop the balls
	if (nLevel == 0 && m_nStatus == PITCH_STATUS_LANDED)
	{
		std::vector<Point4i> newTrace(m_nCount);
		newTrace.clear();
		int nDropCount = 0;
		for (int i = 0; i < m_nCount; i++)
		{
			cv::Point3f p2;
			if (GetBallLocationAtY(m_vTrace[i].y, p2.x, p2.y, p2.z))
			{
				float dx = m_vTrace[i].x - p2.x;
				float dz = m_vTrace[i].z - p2.z;
				float dist = sqrt(dx * dx + dz * dz);
				if (dist < 15.0f && dist <= g_sConfigData.m_fErrorLimit3D)
				{
					m_vTrace[i].flag &= ~BALL_FLAG_OUT;
				}
				else
				{
					//m_vTrace[i].x = (int)round(p2.x);
					//m_vTrace[i].z = (int)round(p2.z);
					m_vTrace[i].flag &= ~BALL_FLAG_OUT;
					//m_vTrace[i].flag |= BALL_FLAG_CALCULATED;

				}
				newTrace.push_back(m_vTrace[i]);
			}
			else
			{
				m_vTrace[i].flag |= BALL_FLAG_OUT;
				nDropCount++;
			}
		}
		if (nDropCount > 0 && (float) nDropCount / (float) m_nCount < 0.8f)
		{
			m_vTrace.clear();
			m_nCount = (int) newTrace.size();
			for (size_t i = 0; i < m_nCount; i++)
			{
				m_vTrace.push_back(newTrace[i]);
			}
			newTrace.clear();
			if (m_vTrace.size() > 5)
			 nDataCount = Smoothe(1);
		}
	}
#endif
	return nDataCount;
}

bool CPitch::GetBallLocationAtY(int nY, Point4i & pBall)
{
	float x, y, z;
	if (GetBallLocationAtY(nY, x, y, z))
	{
		pBall = { (int)round(x), (int)round(y), (int)round(z) };
		return true;
	}
	return false;
}
bool CPitch::GetBallLocationAtY(int nY, float& pBallX, float& pBallY, float& pBallZ)
{
	int nCount = (int)m_vSmooth.size();
	
	if (nCount > 5 && nY >= m_vSmooth[0].y && nY <= m_vSmooth[nCount-1].y)
	{
		double t, t1, t2, sq, d;

		// Get PitchTime
		int tPitch = -1000;
		int tPitchIdx = -1;
		for (int i = nCount -1; i > 1; i--)
		{
			if (nY == m_vSmooth[i].y)
			{
				tPitch = m_vSmooth[i].t;
				tPitchIdx = i;
				break;
			}
			else if (nY < m_vSmooth[i].y && nY >= m_vSmooth[i - 1].y)
			{
				tPitch = m_vSmooth[i-1].t;
				tPitchIdx = i - 1;
				break;
			}
		}
		if (tPitch == -1000 || tPitchIdx == -1) 
			return false;
		tPitch -= m_vSmooth[0].t;

		// Get Calculated PitchTime
		// nY = coef[Y][0] + coef[y][1] * t + coef[y][2] * t * t
		// t = (coef[Y] + sqrt(coef[1][1]*coef[1][1] - 4 * coef[Y][2] * (coef[Y][0] - nY)))/ (2 *coef[Y][2])
		d = coef[1][1] * coef[1][1] - 4 * coef[1][2] * (coef[1][0] - nY);
		if (d > 0)
		{
			// We have good coef's, calculate!
			sq = sqrt(d);
			t1 = (coef[1][1] + sq) / (-2 * coef[1][2]);
			t2 = (coef[1][1] - sq) / (-2 * coef[1][2]);
			t = abs(t1 - tPitch) < abs(t2 - tPitch) ? t1 : t2;

			pBallX = (float)(coef[0][0] + coef[0][1] * t + coef[0][2] * t * t);
			pBallY = (float)(coef[1][0] + coef[1][1] * t + coef[1][2] * t * t);
			pBallZ = (float)(coef[2][0] + coef[2][1] * t + coef[2][2] * t * t);
		}
		else
		{
			// Interpolate from the samples
			double dx = (double)m_vSmooth[tPitchIdx].x - m_vSmooth[tPitchIdx - 1].x;
			double dy = (double)m_vSmooth[tPitchIdx].y - m_vSmooth[tPitchIdx - 1].y;
			double dz = (double)m_vSmooth[tPitchIdx].z - m_vSmooth[tPitchIdx - 1].z;
			double ty = (double)nY - m_vSmooth[tPitchIdx].y;

			pBallX = (float)(m_vSmooth[tPitchIdx].x + dx * ty / dy);
			pBallY = (float) nY;
			pBallZ = (float)(m_vSmooth[tPitchIdx].z + dz * ty / dy);
		}
		return true;
	}
	// Try with original trace data
	else if ((nCount = (int)m_vTrace.size()) > 5)
	{
		// Get PitchTime
		int tPitch = -1000;
		int tPitchIdx = -1;
		for (int i = nCount - 1; i > 1; i--)
		{
			if (nY == m_vTrace[i].y)
			{
				tPitch = m_vTrace[i].t;
				tPitchIdx = i;
				break;
			}
			else if (nY < m_vTrace[i].y && nY >= m_vTrace[i - 1].y)
			{
				tPitch = m_vTrace[i - 1].t;
				tPitchIdx = i - 1;
				break;
			}
		}
		if (tPitch == -1000 || tPitchIdx == -1)
			return false;

		// Interpolate from the samples
		double dx = (double)m_vTrace[tPitchIdx].x - m_vTrace[tPitchIdx - 1].x;
		double dy = (double)m_vTrace[tPitchIdx].y - m_vTrace[tPitchIdx - 1].y;
		double dz = (double)m_vTrace[tPitchIdx].z - m_vTrace[tPitchIdx - 1].z;
		double ty = (double)nY - m_vTrace[tPitchIdx].y;

		pBallX = (float)(m_vTrace[tPitchIdx].x + dx * ty / dy);
		pBallY = (float) nY;
		pBallZ = (float)(m_vTrace[tPitchIdx].z + dz * ty / dy);
		return true;
	}
	return false;
}

bool CPitch::GetTimeAtY(int nY, double & fTime)
{
	// Try with the Smooth Data First
	int nCount = (int)m_vSmooth.size();
	if (nCount > 5)
	{
		double t1, t2, sq, d;

		// Get PitchTime
		int tPitch = -1000;
		if (nY == -17000)
		{
			tPitch = 0;
		}
		else
		{
			for (int i = nCount - 1; i > 1; i--)
			{
				if (m_vSmooth[i].y == nY)
				{
					fTime = m_vSmooth[i].t;
					return true;;
				}
				else if (m_vSmooth[i].y > nY && m_vSmooth[i - 1].y < nY)
				{
					tPitch = m_vSmooth[i - 1].t;
					break;
				}
				else if (m_vSmooth[i].y <= nY)
				{
					tPitch = i;
					break;
				}
			}
		}

		// Get Calculated PitchTime
		// nY = coef[Y][0] + coef[y][1] * t + coef[y][2] * t * t
		// t = (coef[Y] + sqrt(coef[1][1]*coef[1][1] - 4 * coef[Y][2] * (coef[Y][0] - nY)))/ (2 *coef[Y][2])
		d = coef[1][1] * coef[1][1] - 4 * coef[1][2] * (coef[1][0] - nY);
		if (d > 0)
		{
			// We have good coef's, calculate!
			sq = sqrt(d);
			t1 = (coef[1][1] + sq) / (-2 * coef[1][2]);
			t2 = (coef[1][1] - sq) / (-2 * coef[1][2]);
		fTime = abs(t1 - tPitch) < abs(t2 - tPitch) ? t1 : t2;
		}
		else
		{
			// Interpolate from the samples
			double dy;
			if (tPitch > 0)
				dy = (double)m_vSmooth[tPitch].y - m_vSmooth[tPitch - 1].y;
			else
				dy = (double)m_vSmooth[1].y - m_vSmooth[0].y;
			fTime = tPitch + ((double)nY - m_vSmooth[0].y) / dy;
		}
		return true;
	}

	// Try with original trace data
	if ((nCount = (int)m_vTrace.size()) > 5)
	{
		// Get PitchTime
		int tPitch = -1000;
		for (int i = nCount - 1; i > 1; i--)
		{
			if (m_vTrace[i].y <= nY && m_vTrace[i - 1].y > nY)
			{
				tPitch = m_vTrace[i - 1].t;
				break;
			}
		}
		if (tPitch < 0)
			return false;

		// Interpolate from the samples
		double dy = (double)m_vTrace[tPitch].y - m_vTrace[tPitch - 1].y;
		fTime = tPitch + ((double)nY - m_vTrace[tPitch].y)/ dy;
		return true;
	}
	return false;
}

bool CPitch::Save(FILE * fp, int nBallIndex)
{
	if (fp == NULL) return false;
	
	int year, month, day, hour, minute, second;
	year = m_cStartTime.GetYear();
	month = m_cStartTime.GetMonth();
	day = m_cStartTime.GetDay();
	hour = m_cStartTime.GetHour();
	minute = m_cStartTime.GetMinute();
	second = m_cStartTime.GetSecond();

	int nCount = (int)m_vTrace.size();
	fprintf(fp, "Pitch %d (%d balls detected)\r\n", nBallIndex, nCount);
	fprintf(fp, "Date Time: %d %d %d %d:%02d:%02d\r\n", year, month, day, hour, minute, second);
	for (int n = 0; n < nCount; n++)
	{
		Point4i *p = &m_vTrace[n];
		fprintf(fp, "Ball %2d: %5d, %5d, %5d (%d, %d)\r\n", n, p->x, p->y, p->z, p->t, p->flag);
	}
	return true;
}

bool CPitch::Load(FILE * fp)
{
	if (fp == NULL) return false;
	int year, month, day, hour, minute, second;
	Clear();
	int nBallIndex;
	int nCount = (int)m_vTrace.size();
	fscanf_s(fp,"Pitch %d (%d balls detected)\r\n", &nBallIndex, &nCount);
	fscanf_s(fp, "Date Time: %d %d %d %d:%02d:%02d\r\n", &year, &month, &day, &hour, &minute, &second);
	m_cStartTime = CTime::CTime(year, month, day, hour, minute, second);
	for (int n = 0; n < nCount; n++)
	{
		Point4i p;
		int idx;
		fscanf_s(fp, "Ball %2d: %d, %d, %d (%d, %d)\r\n", &idx, &(p.x), &(p.y), &(p.z), &(p.t), &(p.flag));
		m_vTrace.push_back(p);
		m_nCount++;
	}
	m_nTimeStarted = m_vTrace[0].t;
	m_nTimePassed = m_nTimeCode;
	m_nTicks = (m_nCount + 3) * 1001 / 60;

	for (int i = 1; i < m_nCount - 1; i++)
	{
		m_vTrace[i].ip = innerProductNormal(m_vTrace[i], m_vTrace[i - 1], m_vTrace[i + 1]);
	}
	if (m_nCount > 2)
	{
		m_vTrace[0].ip = m_vTrace[1].ip;
		m_vTrace[m_nCount - 1].ip = m_vTrace[m_nCount - 2].ip;
	}

	PostPitchCompletionProcess();
	return true;
}

void CPitch::GenerateSmoothData()
{
	// Least Square Method - 2nd degree polinomial
	// Prepare the data set quadruple of <time, x, y, z>
	double time[96];
	double p[3][96];
	int idx = 0;
	int nDataCount;

	for (int i = 0; i < m_nCount; i++)
	{
		if (m_vTrace[i].flag == BALL_FLAG_FOUND && m_vTrace[i].ip < g_fIPNormal)
		{
			time[idx] = (double)(m_vTrace[i].t - m_vTrace[0].t);
			p[0][idx] = (double)m_vTrace[i].x;
			p[1][idx] = (double)m_vTrace[i].y;
			p[2][idx] = (double)m_vTrace[i].z;
			if (++idx > 36) break;
		}
	}
	nDataCount = idx;
	if (nDataCount > 36)
		nDataCount = 36;

	if (nDataCount > 5)
	{

		// run LS for each x, y, and z
		concurrency::parallel_for(0, 3, [&](int cidx)
		// C#
		// for (int cidx = 0; i < 3; i++)
		{
			ls2(nDataCount, time, p[cidx], coef[cidx]);
		});

		// Reconstrect 
		// go back to time when y is greater than -16000
		idx = 0;
		double fY = coef[1][0];
		while (fY > -16000 && idx > -10)
		{
			idx--;
			fY = coef[1][0] + coef[1][1] * idx + coef[1][2] * idx * idx;
		}

		int t = 0;
		for (int i = idx; i < m_nCount + 10; i++)
		{
			Point4i p;
			p.t = t++;
			p.flag = BALL_FLAG_CALCULATED;
			p.y = (int)round(coef[1][0] + coef[1][1] * i + coef[1][2] * i * i);
			p.x = (int)round(coef[0][0] + coef[0][1] * i + coef[0][2] * i * i);
			p.z = (int)round(coef[2][0] + coef[2][1] * i + coef[2][2] * i * i);

			if (p.z < 0) break;

			if (IsGoodPoint(p))
				m_vSmooth.push_back(p);

			if (p.y > 1000)	break;
		}
		if ((nDataCount = (int)m_vSmooth.size()) < 10)
		{
			if (nDataCount > 0) m_vSmooth.clear();
		}
	}
}

bool CPitch::GetSpeed(double & fAvg, double & fMax, double & fMin)
{
	//if (m_sPitchData.pitch_speed > 50.0 && m_sPitchData.pitch_speed < 180.0)
	{
		double d;
		int nCount = (int)m_vSmooth.size();
		double t1, t2;
		if (nCount > 18)
		{
			double t0 = m_vSmooth[0].t;
			double tn;
			if (!GetTimeAtY(0, tn)) tn = (double)m_vSmooth[nCount - 1].t;
			double vx, vy, vz;
			vx = coef[0][1] + 2.0 * coef[0][2] * t0;
			vy = coef[1][1] + 2.0 * coef[1][2] * t0;
			vz = coef[2][1] + 2.0 * coef[2][2] * t0;
			fMax = sqrt(vx * vx + vy * vy + vz * vz) * 216 / 1001;

			vx = coef[0][1] + 2.0 * coef[0][2] * tn;
			vy = coef[1][1] + 2.0 * coef[1][2] * tn;
			vz = coef[2][1] + 2.0 * coef[2][2] * tn;
			fMin = sqrt(vx * vx + vy * vy + vz * vz) * 216 / 1001;

			tn = (tn + t0) / 2.0;
			vx = coef[0][1] + 2.0 * coef[0][2] * tn;
			vy = coef[1][1] + 2.0 * coef[1][2] * tn;
			vz = coef[2][1] + 2.0 * coef[2][2] * tn;
			fAvg = sqrt(vx * vx + vy * vy + vz * vz) * 216 / 1001;
		}
		else 
		if (nCount > 12)
		{
			d = distance3Di(m_vSmooth[0], m_vSmooth[1]);
			t1 = m_vSmooth[0].t;
			t2 = m_vSmooth[1].t;
			fMax = (int)round(d * 216 / 1001 / (t2 - t1));

			t1 = m_vSmooth[nCount-3].t;
			t2 = m_vSmooth[nCount-2].t;
			d = distance3Di(m_vSmooth[nCount - 2], m_vSmooth[nCount - 3]);
			fMin = (int)round(d * 216 / 1001 / (t2 - t1));

			d = 0;
			t1 = m_vSmooth[0].t;
			t2 = m_vSmooth[nCount - 2].t;
			for (int i = 0; i < nCount - 2; i++)
				d += distance3Di(m_vSmooth[i], m_vSmooth[i + 1]);
			fAvg = (int)round(d * 216 / 1001 / (t2 - t1));
		}
		else
		{
			fAvg = 100;
			fMax = fAvg + 4.5;
			fMin = fAvg - 4.5;
		}
		return true;
	}
	return false;
}

//Polynomial Fit
#define POLY_DEGREE_2 2
int ls2(int nSampleSize, double *x, double *y, double *coef)
{
	int i, j, k;
	double X[2 * POLY_DEGREE_2 + 1];					//Array that will store the values of sigma(xi),sigma(xi^2),sigma(xi^3)....sigma(xi^2n)
	double Y[POLY_DEGREE_2 + 1];						//Array to store the values of sigma(yi),sigma(xi*yi),sigma(xi^2*yi)...sigma(xi^POLY_DEGREE_2*yi)
	double B[POLY_DEGREE_2 + 1][POLY_DEGREE_2 + 2];		//B is the Normal matrix(augmented) that will store the equations, 'coef' is for value of the final coefficients
	memset(X, 0, sizeof(X));
	memset(Y, 0, sizeof(Y));
	memset(B, 0, sizeof(B));
	coef[0] = 0.0;
	coef[1] = 0.0;
	coef[2] = 0.0;

	for (i = 0; i < 2 * POLY_DEGREE_2 + 1; i++)
	{
		X[i] = 0;
		for (j = 0; j < nSampleSize; j++)
			X[i] += pow(x[j], i);        //consecutive positions of the array will store nSampleSize,sigma(xi),sigma(xi^2),sigma(xi^3)....sigma(xi^2n)
	}

	for (i = 0; i <= POLY_DEGREE_2; i++)
		for (j = 0; j <= POLY_DEGREE_2; j++)
			B[i][j] = X[i + j];            //Build the Normal matrix by storing the corresponding coefficients at the right positions except the last column of the matrix

	for (i = 0; i < POLY_DEGREE_2 + 1; i++)
	{
		Y[i] = 0;
		for (j = 0; j < nSampleSize; j++)
			Y[i] += pow(x[j], i)*y[j];        //consecutive positions will store sigma(yi),sigma(xi*yi),sigma(xi^2*yi)...sigma(xi^POLY_DEGREE_2*yi)
	}
	
	for (i = 0; i <= POLY_DEGREE_2; i++)
			B[i][POLY_DEGREE_2 + 1] = Y[i];                //load the values of Y as the last column of B(Normal Matrix but augmented)

	int nPloy2CoefCount = POLY_DEGREE_2 + 1;                //POLY_DEGREE_2 is made POLY_DEGREE_2+1 because the Gaussian Elimination part below was for POLY_DEGREE_2 equations, but here POLY_DEGREE_2 is the degree of polynomial and for POLY_DEGREE_2 degree we get POLY_DEGREE_2+1 equations

	for (i = 0; i < nPloy2CoefCount; i++)                    //From now Gaussian Elimination starts(can be ignored) to solve the set of linear equations (Pivotisation)
		for (k = i + 1; k < nPloy2CoefCount; k++)
			if (B[i][i] < B[k][i])
				for (j = 0; j <= nPloy2CoefCount; j++)
				{
					double temp = B[i][j];
					B[i][j] = B[k][j];
					B[k][j] = temp;
				}

	for (i = 0; i < nPloy2CoefCount - 1; i++)            //loop to perform the gauss elimination
		for (k = i + 1; k < nPloy2CoefCount; k++)
		{
			double t = B[k][i] / B[i][i];
			for (j = 0; j <= nPloy2CoefCount; j++)
				B[k][j] = B[k][j] - t*B[i][j];    //make the elements below the pivot elements equal to zero or elimnate the variables
		}

	for (i = nPloy2CoefCount - 1; i >= 0; i--)                //back-substitution
	{                        //x is an array whose values correspond to the values of x,y,z..
		coef[i] = B[i][nPloy2CoefCount];                //make the variable to be calculated equal to the rhs of the last equation
		for (j = 0; j < nPloy2CoefCount; j++)
			if (j != i)            //then subtract all the lhs values except the coefficient of the variable whose value                                   is being calculated
				coef[i] = coef[i] - B[i][j] * coef[j];
		if (B[i][i] < 0.001 && B[i][i] > -0.001)
			coef[i] = 0.0;
		else
			coef[i] = coef[i] / B[i][i];            //now finally divide the rhs by the coefficient of the variable to be calculated
	}
	return 0;
}

// ===================================================================================
//
// Pitch Utility Functions
//
float innerProduct(Point4i v1, Point4i v2)
{
	return (float)(v1.x * v2.x + v1.y * v2.y + v1.z * v2.z);
}

float innerProductNormal(Point4i v1, Point4i v2)
{
	double d1 = sqrt(v1.x * v1.x + v1.y * v1.y + v1.z * v1.z);
	double d2 = sqrt(v2.x * v2.x + v2.y * v2.y + v2.z * v2.z);
	return (float)((v1.x / d1) * (v2.x / d2) + (v1.y / d1) * (v2.y / d2) + (v1.z / d1) * (v2.z / d2));
}

// V1 = (p1 - p0), V2 = (p2 - p0)
float innerProductNormal(Point4i p0, Point4i p1, Point4i p2)
{
	Point4i v1, v2;
	v1.x = p1.x - p0.x;
	v1.y = p1.y - p0.y;
	v1.z = p1.z - p0.z;

	v2.x = p2.x - p0.x;
	v2.y = p2.y - p0.y;
	v2.z = p2.z - p0.z;

	return innerProductNormal(v1, v2);
}

float distance3Di(Point4i p1, Point4i p2)
{
	int dx = p1.x - p2.x;
	int dy = p1.y - p2.y;
	int dz = p1.z - p2.z;
	return (float)sqrt(dx*dx + dy * dy + dz * dz);
}