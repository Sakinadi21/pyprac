# SkillSync ER Diagram

```mermaid
erDiagram

    USERS {
        string id PK
        string email
        string password
        string fullName
        string role
    }

    CANDIDATE_PROFILES {
        string id PK
        string userId FK
        string headline
        string bio
    }

    RECRUITER_PROFILES {
        string id PK
        string userId FK
        string companyName
        string industry
    }

    JOBS {
        string id PK
        string recruiterId FK
        string title
        string description
    }

    APPLICATIONS {
        string id PK
        string candidateId FK
        string jobId FK
        string status
    }

    CANDIDATE_SKILLS {
        string id PK
        string candidateProfileId FK
        string skillName
    }

    CANDIDATE_EXPERIENCE {
        string id PK
        string candidateProfileId FK
        string jobTitle
    }

    CANDIDATE_EDUCATION {
        string id PK
        string candidateProfileId FK
        string degree
    }

    SAVED_JOBS {
        string id PK
        string userId FK
        string jobId FK
    }

    COMMUNITY_POSTS {
        string id PK
        string authorId FK
        string title
    }

    COMMUNITY_COMMENTS {
        string id PK
        string postId FK
        string authorId FK
    }

    INTERVIEWS {
        string id PK
        string recruiterId FK
        string candidateId FK
        string applicationId FK
    }

    USERS ||--|| CANDIDATE_PROFILES : owns
    USERS ||--|| RECRUITER_PROFILES : owns

    RECRUITER_PROFILES ||--o{ JOBS : posts

    USERS ||--o{ APPLICATIONS : submits
    JOBS ||--o{ APPLICATIONS : receives

    CANDIDATE_PROFILES ||--o{ CANDIDATE_SKILLS : has
    CANDIDATE_PROFILES ||--o{ CANDIDATE_EXPERIENCE : has
    CANDIDATE_PROFILES ||--o{ CANDIDATE_EDUCATION : has

    USERS ||--o{ SAVED_JOBS : saves
    JOBS ||--o{ SAVED_JOBS : bookmarked

    USERS ||--o{ COMMUNITY_POSTS : creates
    COMMUNITY_POSTS ||--o{ COMMUNITY_COMMENTS : contains
    USERS ||--o{ COMMUNITY_COMMENTS : writes

    APPLICATIONS ||--o{ INTERVIEWS : results_in
    RECRUITER_PROFILES ||--o{ INTERVIEWS : schedules
```