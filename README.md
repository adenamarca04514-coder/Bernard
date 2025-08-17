import React from "react";
import { Link, Route, Routes, useNavigate } from "react-router-dom";

const Start = () => (
  <div>
    <h2>Start</h2>
    <Link to="/signup">Sign Up / Login</Link>
  </div>
);

const SignUp = () => (
  <div>
    <h2>Sign Up / Login</h2>
    <Link to="/choose-role">Continue</Link>
  </div>
);

const ChooseRole = () => (
  <div>
    <h2>Choose Role</h2>
    <Link to="/student/create-profile">Student</Link>
    <br />
    <Link to="/employer/create-profile">Employer</Link>
  </div>
);

// Student Flow Components
const StudentCreateProfile = () => (
  <div>
    <h2>Student: Create Profile</h2>
    <Link to="/student/browse-jobs">Browse Jobs</Link>
  </div>
);
const BrowseJobs = () => (
  <div>
    <h2>Student: Browse Jobs</h2>
    <Link to="/student/job-details">View Job Details</Link>
  </div>
);
const JobDetails = () => (
  <div>
    <h2>Student: Job Details</h2>
    <Link to="/student/apply">Apply for Job</Link>
  </div>
);
const ApplyJob = () => (
  <div>
    <h2>Student: Apply for Job</h2>
    <Link to="/student/notification">Submit Application</Link>
  </div>
);
const Notification = () => (
  <div>
    <h2>Student: Receive Notification</h2>
    <p>End of Student Flow</p>
    <Link to="/">Back to Start</Link>
  </div>
);

// Employer Flow Components
const EmployerCreateProfile = () => (
  <div>
    <h2>Employer: Create Profile</h2>
    <Link to="/employer/post-job">Post Job Listing</Link>
  </div>
);
const PostJob = () => (
  <div>
    <h2>Employer: Post Job Listing</h2>
    <Link to="/employer/receive-applications">View Applications</Link>
  </div>
);
const ReceiveApplications = () => (
  <div>
    <h2>Employer: Receive Applications</h2>
    <Link to="/employer/review-applications">Review Applications</Link>
  </div>
);
const ReviewApplications = () => {
  const navigate = useNavigate();
  return (
    <div>
      <h2>Employer: Review Applications</h2>
      <button onClick={() => navigate("/employer/shortlist")}>Qualified</button>
      <button onClick={() => navigate("/employer/decline")}>Not Qualified</button>
    </div>
  );
};
const Shortlist = () => (
  <div>
    <h2>Employer: Shortlist Candidates</h2>
    <Link to="/employer/schedule-interviews">Schedule Interviews</Link>
  </div>
);
const ScheduleInterviews = () => (
  <div>
    <h2>Employer: Schedule Interviews</h2>
    <p>End of Employer Flow</p>
    <Link to="/">Back to Start</Link>
  </div>
);
const Decline = () => (
  <div>
    <h2>Employer: Decline Application</h2>
    <p>End of Employer Flow</p>
    <Link to="/">Back to Start</Link>
  </div>
);

const JobPortalFlow = () => (
  <Routes>
    <Route path="/" element={<Start />} />
    <Route path="/signup" element={<SignUp />} />
    <Route path="/choose-role" element={<ChooseRole />} />
    {/* Student Routes */}
    <Route path="/student/create-profile" element={<StudentCreateProfile />} />
    <Route path="/student/browse-jobs" element={<BrowseJobs />} />
    <Route path="/student/job-details" element={<JobDetails />} />
    <Route path="/student/apply" element={<ApplyJob />} />
    <Route path="/student/notification" element={<Notification />} />
    {/* Employer Routes */}
    <Route path="/employer/create-profile" element={<EmployerCreateProfile />} />
    <Route path="/employer/post-job" element={<PostJob />} />
    <Route path="/employer/receive-applications" element={<ReceiveApplications />} />
    <Route path="/employer/review-applications" element={<ReviewApplications />} />
    <Route path="/employer/shortlist" element={<Shortlist />} />
    <Route path="/employer/schedule-interviews" element={<ScheduleInterviews />} />
    <Route path="/employer/decline" element={<Decline />} />
  </Routes>
);

export default JobPortalFlow;
