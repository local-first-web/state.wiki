## Scenario

Alice has created a Cevitxe repository: a staff database for an organization that does clandestine work.

#### Sample data

| id     | first    | last      | job_title  | salary |
| ------ | -------- | --------- | ---------- | ------ |
| 123abc | Aldrich  | Ames      | Agent      | 88000  |
| 456qrs | Julius   | Rosenberg | Agent      | 77000  |
| 789stu | Mata     | Hari      | Manager    | 99000  |
| 777xyz | Jonathan | Pollard   | Mail Clerk | 66000  |
| 666gwb | Valerie  | Plame     | Agent      | 101000 |
| 987qed | George   | Smiley    | Agent      | 77000  |

#### Roles

Each actor belongs to one of these roles:

| Role             | Read                     | Write\*          | Admin |
| ---------------- | ------------------------ | ---------------- | :---: |
| hr               | all                      | all              |   ✔   |
| it               | all                      | all              |   ✔   |
| civilian-hr      | all but agents           | all              |       |
| civilian-manager | all but agents           | all but salaries |       |
| civilian         | all but agents, salaries | all              |       |
| auditor          | all                      | none             |       |
| connector        | all                      | all              |       |

\*An actor can only write data they can also read; in this column "all" really means "all visible".

#### Actors

| Actor            | Role        | Notes                    |
| ---------------- | ----------- | ------------------------ |
| **Alice**        | hr          | created the repository   |
| **Bob**          | it          |                          |
| **Carol**        | auditor     |                          |
| **Dan**          | civilian    |                          |
| **Eve**          | (none)      | malicious external actor |
| **Frank**        | hr-civilian |                          |
| **Gloria**       | manager     |                          |
| **ImNotAServer** | connector   | always-on client         |

## Requirements

### Authentication

1. Authentication can be provided by a third party (e.g. OAuth2 via Google or GitHub).
2. An unknown actor like Eve should not be able to connect to the other actors at all.
3. For a new actor to access the dataset for the first time, they have to be online.
4. Once an actor is authenticated, they can continue to use the same authentication token for N days, at which point it expires and they need to re-authenticate before they can synchronize with another actor.

### Authorization

1. **Administrative permissions:** Only roles marked as `admin` can modify permissions, including designating other roles as `admin`.
2. **Record-level permissions:** Some people work in civilian support roles, some work as secret agents. Agents' identities are very sensitive information: Their records should only be visible to users with the appropriate clearance.

   > For record-level permissions, not even the existence of the record should be divulged to actors that don't have read access to them. (For example, a civilian actor shouldn't even know how many agent records there are.)

3. **Field-level permissions:** Salary information is also sensitive, because the organization has not gone through the difficult but ultimately worthwhile process of salary transparency.

   > For field-level permissions, it's OK for actors without read access to know of the existence of the field. (For example, a non-hr )

4. An actor's permissions must be enforced whether or not they're online.
