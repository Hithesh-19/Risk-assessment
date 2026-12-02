# Risk-assessment
<br>

# AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL
### Objective
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.
1. Requirements
AWS Account,
Web Browser,
Internet Connection, 
Amazon S3 access, 
AWS CloudTrail.
<br>
<br>

# PART A — ACCESS AWS CLOUDTRAIL
### Step 1: Login to AWS
1.Open the AWS Management Console. 
2.Sign in using your AWS account. 
3.In the AWS search bar, type CloudTrail. 
4.Select AWS CloudTrail. 
Screenshot 1: AWS CloudTrail dashboard.
<br>
<br>
<img width="1917" height="910" alt="Screenshot 2026-12-02 093653" src="https://github.com/user-attachments/assets/7bfabcb3-421a-4066-a095-2df59553c936" />


### Step 2: Open Event History
1.In the CloudTrail navigation menu, select Event history. 
2.CloudTrail displays recent AWS activity. 
3.Review the available events. 
The Event History page may display information such as:
Event time 
Username 
Event name 
Event source 
Resource type 
Resource name 
Screenshot 2: CloudTrail Event History.
<br>
<br>

<img width="1917" height="907" alt="Screenshot 2026-12-02 094147" src="https://github.com/user-attachments/assets/ccadf35e-c1ee-445f-958a-8f91bb3b1bd3" />


# PART B — ANALYZE A CLOUDTRAIL EVENT
### Step 3: Select an Event
1.From the Event History list, select an S3-related event. 
2.Click the event to open its details. 
3.Examine the event information and the event record/JSON. 
For this experiment, a CreateBucket event can be used.
<br>
<br>
<img width="1917" height="906" alt="Screenshot 2026-12-02 094544" src="https://github.com/user-attachments/assets/bc2f1b6a-f8ba-4f8c-a593-f7703f1f2ed5" />



### Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.
### Record the following information:
### Parameter	Observation
<br>
<img width="472" height="636" alt="image" src="https://github.com/user-attachments/assets/5cfa045d-69c1-44f1-8085-aa503fbeeabf" />

<br>
<br>
Meaning of Important Fields

### Field	Meaning

<img width="695" height="322" alt="image" src="https://github.com/user-attachments/assets/1bd07c8c-691a-48b9-8e0a-29954cafb82c" />
<br>

Screenshot 3: CreateBucket event details.


# PART C — IDENTIFY ANOTHER CLOUDTRAIL EVENT
### Step 5: Select Another Event
1.Return to CloudTrail → Event history. 
2.Select another event. 
3.Open its details. 
4.Record the important fields. 
For example, an event such as:
AutomatedDefaultVpcCreation
may be present.
This event is associated with Amazon EC2.

<br>
<br>

<img width="1917" height="907" alt="Screenshot 2026-12-02 095756" src="https://github.com/user-attachments/assets/62e5d879-c78b-4648-b421-ae52a31fdb6a" />
<br>

### Step 6: Analyze the Second Event
Record:
Parameter	Observation
<img width="547" height="577" alt="image" src="https://github.com/user-attachments/assets/bdb405fd-dd18-411f-8ae1-37730526ed2b" />


<br>
Screenshot 4: Second CloudTrail event details.

<br>
<br>

# PART D — COMPARE THE EVENTS
### Step 7: Prepare the Audit Comparison
### Compare the two CloudTrail events.
<br>
<img width="787" height="605" alt="image" src="https://github.com/user-attachments/assets/f3b9da10-d889-4a9f-8bb9-97a6df709c26" />


<br>
<br>

# PART E — SECURITY AUDIT ANALYSIS
### Step 8: Identify Who, What, When and Where
For each event, identify:
WHO?
Who or which identity performed/generated the activity?
WHAT?
What AWS operation was performed?
WHEN?
At what date and time did the activity occur?
WHERE?
In which AWS Region did the activity occur?
RESULT?
Was the operation successful or did it generate an error?
<br>
<br>

### Step 9: Prepare the Final Audit Table
Students should prepare a final table similar to the following:
<img width="1022" height="326" alt="image" src="https://github.com/user-attachments/assets/11e28104-ec5f-47e7-b5fe-a4396ac8ef7d" />


# PART F — SCREENSHOTS TO SUBMIT
Students should capture the following screenshots:
1.AWS CloudTrail Dashboard 
2.CloudTrail Event History 
3.CreateBucket Event Details 
4.Second CloudTrail Event Details 
5.Final Audit/Observation Table
<br>
<br>

# RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Different AWS events were examined based on event time, user identity, event name, event source, AWS Region, read-only status, and error status. The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, and investigation of cloud activities.
