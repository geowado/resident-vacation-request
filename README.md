import React, { useState } from 'react';
import { Send, CheckCircle, Calendar } from 'lucide-react';

export default function VacationRequestApp() {
  const [name, setName] = useState('');
  const [startDate, setStartDate] = useState('');
  const [endDate, setEndDate] = useState('');
  const [leaveType, setLeaveType] = useState('');
  const [courseDetails, setCourseDetails] = useState('');
  const [conferenceDetails, setConferenceDetails] = useState('');
  const [traumaClinic, setTraumaClinic] = useState(false);
  const [opdClinic, setOpdClinic] = useState(false);
  const [call, setCall] = useState(false);
  const [pedsOpdClinic, setPedsOpdClinic] = useState(false);
  const [submitted, setSubmitted] = useState(false);

  const today = new Date().toISOString().split('T')[0];

  const leaveTypes = [
    'Vacation',
    'Flex Day',
    'Professional Day',
    'Bereavement',
    'Sick Day',
    'Course - specify below',
    'Conference Attendance - specify below',
    'Medical Leave'
  ];

  const handleSubmit = () => {
    const subject = encodeURIComponent(`Vacation Request - ${name} - ${startDate} to ${endDate}`);
    
    const coverageItems = [];
    if (traumaClinic) coverageItems.push('Trauma Clinic');
    if (opdClinic) coverageItems.push('OPD Clinic');
    if (call) coverageItems.push('Call');
    if (pedsOpdClinic) coverageItems.push('Peds OPD Clinic');
    
    const coverageStatus = coverageItems.length > 0 
      ? coverageItems.join(', ') 
      : 'None indicated';

    const body = encodeURIComponent(`RESIDENT VACATION REQUEST

Resident Name: ${name}
Leave Type: ${leaveType}
${leaveType === 'Course - specify below' && courseDetails ? `Course Details: ${courseDetails}` : ''}
${leaveType === 'Conference Attendance - specify below' && conferenceDetails ? `Conference Details: ${conferenceDetails}` : ''}

DATES:
Start Date: ${startDate}
End Date: ${endDate}

COVERAGE ADDRESSED FOR:
${coverageStatus}

---
Please reply to this email with "Approved" or "Denied" along with any comments.

This request was submitted via the Resident Vacation Request system.`);

    window.location.href = `mailto:Jakisha.Shepherd@advocatehealth.org?subject=${subject}&body=${body}`;
    
    setSubmitted(true);
    setTimeout(() => {
      setName('');
      setStartDate('');
      setEndDate('');
      setLeaveType('');
      setCourseDetails('');
      setConferenceDetails('');
      setTraumaClinic(false);
      setOpdClinic(false);
      setCall(false);
      setPedsOpdClinic(false);
      setSubmitted(false);
    }, 3000);
  };

  const isValid = name && startDate && endDate && leaveType;

  return (
    <div className="min-h-screen bg-gradient-to-br from-amber-50 to-yellow-100 p-4">
      <div className="max-w-2xl mx-auto">
        <div className="bg-white rounded-lg shadow-lg p-6 mt-8">
          <div className="flex items-center gap-3 mb-6">
            <Calendar className="w-8 h-8 text-yellow-600" />
            <h1 className="text-2xl font-bold text-gray-800">Vacation Request</h1>
          </div>

          {submitted ? (
            <div className="flex flex-col items-center justify-center py-12">
              <CheckCircle className="w-16 h-16 text-green-500 mb-4" />
              <h2 className="text-xl font-semibold text-gray-800 mb-2">Request Submitted!</h2>
              <p className="text-gray-600 text-center">Your email client should open with the vacation request.</p>
            </div>
          ) : (
            <div className="space-y-4">
              <div>
                <label className="block text-sm font-medium text-gray-700 mb-1">
                  Resident Name *
                </label>
                <input
                  type="text"
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-yellow-600 focus:border-transparent"
                  placeholder="Your name"
                />
              </div>

              <div className="grid grid-cols-2 gap-3">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">
                    Start Date *
                  </label>
                  <input
                    type="date"
                    value={startDate}
                    onChange={(e) => setStartDate(e.target.value)}
                    min={today}
                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-yellow-600 focus:border-transparent"
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-1">
                    End Date *
                  </label>
                  <input
                    type="date"
                    value={endDate}
                    onChange={(e) => setEndDate(e.target.value)}
                    min={startDate || today}
                    className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-yellow-600 focus:border-transparent"
                  />
                </div>
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">
                  Type of Leave *
                </label>
                <div className="space-y-2">
                  {leaveTypes.map((type) => (
                    <label key={type} className="flex items-center cursor-pointer">
                      <input
                        type="radio"
                        name="leaveType"
                        value={type}
                        checked={leaveType === type}
                        onChange={(e) => setLeaveType(e.target.value)}
                        className="w-4 h-4 text-yellow-600 focus:ring-yellow-500"
                      />
                      <span className="ml-2 text-gray-700">{type}</span>
                    </label>
                  ))}
                </div>
                
                {leaveType === 'Course - specify below' && (
                  <div className="mt-3">
                    <input
                      type="text"
                      value={courseDetails}
                      onChange={(e) => setCourseDetails(e.target.value)}
                      className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-yellow-600 focus:border-transparent"
                      placeholder="Specify course name or details"
                    />
                  </div>
                )}
                
                {leaveType === 'Conference Attendance - specify below' && (
                  <div className="mt-3">
                    <input
                      type="text"
                      value={conferenceDetails}
                      onChange={(e) => setConferenceDetails(e.target.value)}
                      className="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-yellow-600 focus:border-transparent"
                      placeholder="Specify conference name or details"
                    />
                  </div>
                )}
              </div>

              <div className="bg-gray-50 p-4 rounded-lg">
                <label className="block text-sm font-medium text-gray-700 mb-3">
                  Coverage Addressed (check all that apply)
                </label>
                <div className="space-y-2">
                  <label className="flex items-center cursor-pointer">
                    <input
                      type="checkbox"
                      checked={traumaClinic}
                      onChange={(e) => setTraumaClinic(e.target.checked)}
                      className="w-4 h-4 text-yellow-600 rounded focus:ring-yellow-500"
                    />
                    <span className="ml-2 text-gray-700">Trauma Clinic</span>
                  </label>
                  
                  <label className="flex items-center cursor-pointer">
                    <input
                      type="checkbox"
                      checked={opdClinic}
                      onChange={(e) => setOpdClinic(e.target.checked)}
                      className="w-4 h-4 text-yellow-600 rounded focus:ring-yellow-500"
                    />
                    <span className="ml-2 text-gray-700">OPD Clinic</span>
                  </label>
                  
                  <label className="flex items-center cursor-pointer">
                    <input
                      type="checkbox"
                      checked={call}
                      onChange={(e) => setCall(e.target.checked)}
                      className="w-4 h-4 text-yellow-600 rounded focus:ring-yellow-500"
                    />
                    <span className="ml-2 text-gray-700">Call</span>
                  </label>
                  
                  <label className="flex items-center cursor-pointer">
                    <input
                      type="checkbox"
                      checked={pedsOpdClinic}
                      onChange={(e) => setPedsOpdClinic(e.target.checked)}
                      className="w-4 h-4 text-yellow-600 rounded focus:ring-yellow-500"
                    />
                    <span className="ml-2 text-gray-700">Peds OPD Clinic</span>
                  </label>
                </div>
              </div>

              <button
                onClick={handleSubmit}
                disabled={!isValid}
                className="w-full bg-black text-white py-3 px-6 rounded-lg font-medium hover:bg-gray-800 disabled:bg-gray-300 disabled:cursor-not-allowed flex items-center justify-center gap-2 transition-colors"
              >
                <Send className="w-5 h-5" />
                Submit Request
              </button>
            </div>
          )}
        </div>

        <p className="text-center text-sm text-gray-600 mt-4" style={{ opacity: 0.6 }}>
          Built by Brian Downs
        </p>
      </div>
    </div>
  );
}# resident-vacation-request
