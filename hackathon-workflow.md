# Hackathon Student Workflow

Your team already has:
- a team GitHub account
- a private team forked repository
- the required private setup completed by the admin team

Your job is to:
1. sign in to your team GitHub account
2. make sure all team members are added as contributors if needed (keep our admin accounts as contributor too)
3. clone the team repository
4. create 5 challenge branches
5. complete each challenge with:
   - a solution
   - a requirements + acceptance criteria markdown file
   - tests
1. create 1 final branch containing the full integrated submission
2. open the required PRs
3. submit your presentation to the repository

---

## 1. What Your Team Must Submit

Per team, you must submit:

- **5 challenge branches / PRs** (one per challenge linked to the relevant issues)
- **1 final branch / PR** (integrated submission)
- **1 presentation file** committed to the repository before the end

---

## 2. Assigned Teams and Names

Use your assigned team name when creating, submitting or uploading any deliverables, such as code or PowerPoints.
### Teams

`Ruby`
- William Sunderland
- Anna Langan
- Raffael Richter
- Milan Tamang

`Sapphire`
- Arronnya Zakaria
- Sanidhya Arora
- Ailbhe De Burca
- Jake O'Reilly

`Emerald`
- Lidia Vilanueva
- Gwyneth Rose Willis
- Samual Rosiji
- Frida Gurn

`Diamond`
- Julie Sery
- Kush Voorakkara
- Aidan Anthony
- Nazarii Konechnyi

---

## 3. First-Time Setup

### 3.1 Sign in to the team GitHub account
Use the credentials provided for your team's GitHub account.

---

### 3.2 Check contributors
If all 4 students are not already added, add them now.

In GitHub:
1. open the team repository
2. go to **Settings**
3. click **Collaborators**
4. click **Add people**
5. add each missing teammate by GitHub username or email
6. wait for them to accept the invite

> If the admin/judging accounts are already added, leave them as-is.

---

### 3.3 Clone the repository
Clone the team repository locally:

```bash
git clone https://github.com/<team-account>/<repo-name>.git
cd <repo-name>
```

If `main` already has the latest code, you are ready to start.

---

## 4. Branch Naming

Use these branch names exactly:

```text
team/<team-name>/ch-01
team/<team-name>/ch-02
team/<team-name>/ch-03
team/<team-name>/ch-04
team/<team-name>/ch-05
team/<team-name>/final
```

Examples:
- `team/ruby/ch-01`
- `team/sapphire/ch-03`
- `team/emerald/final`
- `team/diamond/final`

---

## 5. Challenge Workflow (Repeat for Challenges 01–05)

### 5.1 Start from latest `main`
Before starting each challenge:

```bash
git checkout main
git pull
```

---

### 5.2 Create the challenge branch

```bash
git checkout -b team/<team-name>/ch-01
```

Replace `01` with the challenge number.

---

### 5.3 Build the solution
For each challenge:
- review the challenge issue on the **original private organizer repository**
- develop your own **requirements** and **acceptance criteria (ACs)**
- implement the solution
- add/update tests
- make sure the challenge can be demoed clearly


---

### 5.4 Commit your work
Make clear commits as you work:

```bash
git add .
git commit -m "ch01(<team-name>): implement <short summary>"
```

You can make multiple commits while working.

---

### 5.5 Push the branch

```bash
git push -u origin team/<team-name>/ch-01
```

---

### 5.6 Open the challenge PR
Open a PR for that challenge using your team's submission flow.

### PR title
```text
[<team-name>] Challenge 01 — <short summary>
```

### PR description
```text
Refs <organizer-owner>/<organizer-repo>#<challenge-issue-number>

Acceptance Criteria:
- [x] AC1 ...
- [x] AC2 ...

How to test:
1. ...
2. ...
```

### Important
Each PR **must link to the correct challenge issue** on the **original private organizer repository**.

Examples:
```text
Refs organizer-org/hackathon-2026#12
Refs organizer-org/hackathon-2026#13
```

Repeat this for all 5 challenges.

---

## 6. Final Branch Workflow

After all 5 challenge branches are complete, create the final integrated branch.

### 6.1 Create the final branch

```bash
git checkout main
git pull
git checkout -b team/<team-name>/final
```

---

### 6.2 Merge the 5 challenge branches

```bash
git merge --no-ff team/<team-name>/ch-01
git merge --no-ff team/<team-name>/ch-02
git merge --no-ff team/<team-name>/ch-03
git merge --no-ff team/<team-name>/ch-04
git merge --no-ff team/<team-name>/ch-05
```

Resolve any conflicts if needed.

---

### 6.3 Push the final branch

```bash
git push -u origin team/<team-name>/final
```

---

### 6.4 Open the final PR

#### PR title
```text
[<team-name>] FINAL Submission
```

#### PR description
```text
Final submission covering:
Refs <organizer-owner>/<organizer-repo>#<issue-1>
Refs <organizer-owner>/<organizer-repo>#<issue-2>
Refs <organizer-owner>/<organizer-repo>#<issue-3>
Refs <organizer-owner>/<organizer-repo>#<issue-4>
Refs <organizer-owner>/<organizer-repo>#<issue-5>
```

This is your **main submission PR**.


---

## 7. Minimum Challenge Quality Requirements

For **each challenge**, make sure you include:

### 7.1 Requirements coverage
Your solution must clearly address the original challenge requirements.

### 7.2 Acceptance criteria coverage
Each challenge must also include a **requirements + ACs markdown file** written by your team and committed with that challenge.

### 7.3 Tests
Each challenge must include tests where appropriate.
#### Minimum requirement
- **Unit tests are required**
#### Bonus
- **Integration tests are a bonus**

---

## 8. Presentation Requirements

At the end of the hackathon, your team must prepare a short presentation and **commit it to the repository**.

### 8.1 Where to store it
Add your presentation under a clear folder such as:

```text
presentation/
  final-presentation.pptx
```

or, if using PDF:

```text
presentation/
  final-presentation.pdf
```

### 8.2 What the presentation must cover
Your presentation must include:

#### 1. Outline your process for completing each challenge
Explain the flow for each challenge:
- requirements / ACs
- implementation
- testing

#### 2. Outline who did what
Clearly explain each team member's contribution.

#### 3. Demo your project
Show the working solution.

### 8.3 Recommended structure
1. quick team intro
2. challenge-by-challenge overview
3. who worked on what
4. live demo
5. short wrap-up

---

## 9. Final Team Checklist

Before submission, confirm that you have:

- [ ] all 5 challenge branches created
- [ ] all 5 challenge PRs opened
- [ ] each PR links to the correct challenge issue on the original private organizer repo
- [ ] `requirements-and-acs.md` included for each challenge
- [ ] unit tests included for each challenge
- [ ] final branch created
- [ ] final PR opened
- [ ] presentation committed to the repository
- [ ] presentation covers process, who did what, and demo

---

Good luck and happy hacking 🚀
