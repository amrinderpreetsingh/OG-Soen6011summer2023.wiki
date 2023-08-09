
## Risk Management Table for HireHub Project

| Risk Event      | Description of Risk Event                                           | Potential Hazard                  | Potential Effects of Failure                                      | Probability | Severity | Risk Level | Risk Mitigation & Counter measures                                          |
|-----------------|--------------------------------------------------------------------|-------------------------------|--------------------------------------------------------------------|-------------|----------|------------|--------------------------------------------------------------|
| Data Breach     | Unauthorized access to user data due to security vulnerabilities | Cybersecurity Weakness        | Theft of personal information, loss of trust in the platform       | Medium      | High     | High       | Regular security audits, encryption, access control measures. Scrum's iterative development allows for continuous security enhancements, while Angular and .NetCore's security features bolster the platform against potential breaches. |
| System Downtime | Server or network failures causing website unavailability         | Technical Glitches           | Loss of user engagement, negative reputation                      | Low         | High     | Medium     | Redundancy in server architecture, monitoring systems. incremental development approach ensures early identification and resolution of technical glitches. The reliability of Angular and .NetCore minimizes system downtime. |
| Scope Creep     | Constantly expanding project requirements without control         | Poor Project Management       | Delays, budget overruns, dissatisfaction among stakeholders       | Medium      | High     | High       | Define clear project scope, regular scope reviews . Regular sprint reviews and scope control prevent uncontrolled expansion.            |
| Code Bugs        | Software bugs in the application                             | Coding errors, lack of testing              | Malfunctioning features, application crashes               | High        | Medium   | High       | Implement thorough code reviews. Perform comprehensive testing (unit, integration, and regression). Utilize automated testing tools. |
| Skill Shortage  | Lack of qualified developers to work on the project               | Insufficient Workforce        | Delays in development, compromised product quality                | Low         | Medium   | Low        | Scrum promotes teamwork and collaboration, attracting skilled developers to join the project. For example in this project our tester and Documentor has less familiarity with technologies that we have been using that this problem is solved with repetitive meetings in each sprint | 
| Data Loss       | Accidental deletion or corruption of critical data                | Human Error, Technical Issues | Loss of critical user and job data                                | Low         | High     | Medium     | Automated data backups, versioning systems. emphasis on collaboration reduces human errors leading to data loss. Automated backups and version control in GitHub and use the benefits of branching prevent data loss and aid in data recovery.                |
| Short Time      | One week less than others in the project timeline                 | Limited Time for Development   | Potential delays in completing tasks, rushed development         | High        | High     | High       | Prioritize tasks, efficient time management, frequent communication.time-boxed sprints help in managing time efficiently. | 


### Scrum Methodology and Risk Management

The adoption of the Scrum methodology in the HireHub project played a crucial role in effective risk management. Here's how Scrum contributed to mitigating potential risks:

1. **Early Risk Identification:** During sprint planning, the Scrum team collaboratively identified potential risks associated with tasks and user stories, allowing them to address these risks proactively.

2. **Frequent Communication:** Daily stand-up meetings provided a platform for team members to discuss any emerging risks and roadblocks, facilitating swift action and resolution.

3. **Continuous Improvement:** Retrospective meetings encouraged the team to reflect on risks faced during sprints, leading to process improvements to prevent similar risks in the future.

4. **Adaptability:** Scrum's flexible nature enabled the team to respond quickly to changing project requirements and unforeseen risks, ensuring that the project stayed on track.


By considering these risk events, their potential hazards, and their corresponding risk mitigation strategies along with the effects of using Scrum methodology and the chosen technologies (Angular and .NetCore), the HireHub project can confidently proceed with its development, ensuring a user-friendly web application that facilitates seamless connections between job seekers and employers while mitigating potential risks and delivering a high-quality product.



## Sprint2 Risk Management Table

The following tables present a comprehensive risk management overview for various tasks involved in developing The HireHub. Each table identifies specific risks, their probability and severity levels, and outlines corresponding mitigation strategies to ensure a robust and secure development process.


### Task: Create an account/register (For Employee)

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Inadequate user authentication       | Weak authentication mechanisms leading to data breaches | 🟨 Medium      | 🔴 High     | Implement robust encryption and secure authentication   |
| Data validation issues               | Insufficient validation leading to data corruption      | 🟢 Low         | 🟨 Medium   | Implement strict input validation and error handling    |
| Scalability challenges              | Difficulties in handling a large number of registrations| 🟢 Low         | 🔴 High     | Perform load testing and optimize the registration flow |
| Database vulnerabilities            | Potential database vulnerabilities and data exposure    | 🟢 Low         | 🔴 High     | Implement secure database access and regular audits      |
| User impersonation                  | Unauthorized users posing as others during registration | 🟢 Low         | 🔴 High     | Implement CAPTCHA or other anti-impersonation measures  |


### Task: Login (For Employee and Student)

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Brute-force attacks                  | Repeated login attempts to guess passwords             | 🟨 Medium      | 🔴 High     | Implement account lockouts and rate-limiting            |
| Session management issues           | Vulnerabilities in session handling                     | 🟢 Low         | 🔴 High     | Use secure session management and tokens                |
| Credential theft                     | Unauthorized users might gain access to accounts       | 🟢 Low         | 🔴 High     | Implement secure password storage and authentication    |
| Cross-site scripting (XSS)          | Malicious code injection through login form            | 🟢 Low         | 🔴 High     | Input validation and output encoding                    |
| Social engineering attacks           | Tricking users into revealing login credentials         | 🟢 Low         | 🔴 High     | Educate users about potential threats and phishing      |


### Task: Browse candidates

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Data leakage                        | Unauthorized access to candidate data                   | 🟨 Medium      | 🔴 High     | Implement role-based access controls and encryption     |
| Inaccurate search results          | Search algorithm issues leading to incorrect matches   | 🟨 Medium      | 🟨 Medium   | Conduct thorough testing and adjust search parameters   |
| Performance bottlenecks            | Slow response times during candidate searches           | 🟢 Low         | 🔴 High     | Optimize database queries and improve system scalability|
| Unintuitive user interface          | Difficulty navigating and finding candidates            | 🟢 Low         | 🟨 Medium   | Conduct user testing and iterate based on feedback      |
| Inappropriate content               | Inclusion of offensive or irrelevant content           | 🟢 Low         | 🔴 High     | Implement content moderation and reporting mechanisms   |


### Task: Add job offers

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Job posting inaccuracies            | Incorrect or misleading information in job offers       | 🟢 Low         | 🔴 High     | Establish a review process for job postings             |
| Application overload                | Excessive applications for certain job offers           | 🟨 Medium      | 🔴 High     | Implement application limits and auto-closing           |
| Employer unresponsiveness          | Employers not responding to candidate applications      | 🟢 Low         | 🟨 Medium   | Set up reminders for employers to respond to applicants  |
| Technical glitches                  | Errors in the job posting functionality                 | 🟨 Medium      | 🔴 High     | Conduct thorough testing and monitor system performance |
| Discriminatory job offers          | Violation of equal opportunity regulations              | 🟢 Low         | 🔴 High     | Educate employers about inclusive language and policies  |


### Task: Create profile (For Student)

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Incomplete profiles                 | Users leaving essential profile fields blank            | 🟨 Medium      | 🟨 Medium   | Use user-friendly design and provide clear instructions  |
| Privacy and data exposure          | Unintentional exposure of personal data                 | 🟨 Medium      | 🔴 High     | Offer granular privacy settings for user profiles       |
| Profile duplication                 | Existence of duplicate profiles                          | 🟢 Low         | 🟨 Medium   | Implement algorithms to detect and merge duplicate profiles |
| Media upload issues                 | Problems in uploading or displaying media files         | 🟢 Low         | 🟨 Medium   | Provide guidelines for media formats and conduct testing |
| Fake or fraudulent profiles         | Misrepresentation of identity or qualifications        | 🟢 Low         | 🔴 High     | Implement verification processes for user profiles      |


## Sprint3 Risk Management Table


## Tracking:

### Task 8: Track Posts

| Risk                                 | Description                                              | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|--------------------------------------|----------------------------------------------------------|----------------|-------------|----------------------------------------------------------|
| Data Inaccuracy                           | Inaccurate tracking of employer posts               | 🟨 Medium      | 🟨 Medium   | Regularly update and verify job postings                |
| Data Loss                            | Loss of tracked post data                                | 🟢 Low         | 🔴 High     | Implement data backup and recovery mechanisms          |
| Privacy Concerns                     | Unauthorized access to tracked post data                 | 🟢 Low         | 🔴 High     | Strong access controls and encryption                   |

### Task 9: Track Applications

| Risk                | Description                                | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|---------------------|--------------------------------------------|-------------|----------|----------------------------------------------------------|
| Application Loss    | Technical errors leading to data loss      | 🟢 Low         | 🔴 High     | Implement data synchronization and backup              |
| Data Inconsistency  | Inconsistent application tracking data      | 🟨 Medium      | 🟨 Medium   | Regularly validate and update tracking data            |
| Slow Processing     | Delayed application tracking                | 🟢 Low         | 🟢 Low      | Optimize application tracking system                   |

## Admin:

### Task 10: Manage Profiles

| Risk                | Description                                | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|---------------------|--------------------------------------------|-------------|----------|----------------------------------------------------------|
| Unauthorized Access | Unauthorized access to user profiles      | 🟨 Medium      | 🔴 High     | Strict user authentication and access controls         |
| Data Leakage        | Accidental or intentional data leakage    | 🟢 Low         | 🔴 High     | Encrypt sensitive data and enforce data handling policies |
| User Identity Theft | Stolen user profiles used for identity theft | 🟢 Low         | 🔴 High     | Implement multi-factor authentication                 |

### Task 11: Manage Postings

| Risk                | Description                                | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|---------------------|--------------------------------------------|-------------|----------|----------------------------------------------------------|
| Posting Deletion    | Accidental or unauthorized deletion       | 🟢 Low         | 🟨 Medium   | Implement deletion confirmation and audit trails       |
| Incorrect Tagging   | Incorrectly tagging job posts              | 🟨 Medium      | 🟨 Medium   | Implement post tagging validation                      |
| Posting Duplication | Duplicate job posts creation               | 🟢 Low         | 🟢 Low      | Implement post duplication prevention                 |

### Task 12: Manage Tracking

| Risk                | Description                                | Probability 🔻 | Severity 🔺 | Mitigation Strategy                                      |
|---------------------|--------------------------------------------|-------------|----------|----------------------------------------------------------|
| Data Inconsistency  | Inconsistent tracking data                 | 🟨 Medium      | 🟨 Medium   | Regularly validate and update tracking data            |
| System Glitches     | Technical issues in tracking system        |  🟢 Low         | 🔴 High     | Regular system maintenance and testing                |
| User Error          | Manual errors in tracking data input       | 🟢 Low         | 🟨 Medium   | Implement data validation and error checks             |

