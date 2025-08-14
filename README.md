import csv
import random
from faker import Faker
import datetime as dt

# --------------------
# CONFIG
# --------------------
TOTAL_ROWS = 500_000  # Half million rows
OUTPUT_FILE = "hr_dataset.csv"
CHUNK_SIZE = 50_000  # Write in batches
faker = Faker()

# --------------------
# MASTER LOOKUPS
# --------------------
departments = [(i, faker.word().title() + " Dept") for i in range(1, 11)]
job_titles = [(i, faker.job()) for i in range(1, 21)]
employment_statuses = [(1, "Active"), (2, "On Leave"), (3, "Terminated")]
locations = [(i, faker.city()) for i in range(1, 21)]
education_levels = [(1, "High School"), (2, "Bachelors"), (3, "Masters"), (4, "PhD")]
marital_statuses = [(1, "Single"), (2, "Married"), (3, "Divorced")]
nationalities = [(i, faker.country()) for i in range(1, 21)]
certifications = [(i, f"Certification {i}") for i in range(1, 16)]
employment_types = [(1, "Full-time"), (2, "Part-time"), (3, "Contract")]
cert_status = [(1, "Valid"), (2, "Expired")]
training_programs = [(i, f"Training {i}") for i in range(1, 16)]
skill_categories = [(i, faker.word().title()) for i in range(1, 11)]
reviewer_roles = [(1, "Manager"), (2, "HR"), (3, "Peer")]
learning_paths = [(i, f"Path {i}") for i in range(1, 6)]
cert_providers = [(i, faker.company()) for i in range(1, 8)]
cert_levels = [(1, "Beginner"), (2, "Intermediate"), (3, "Expert")]
review_periods = [(1, "Quarterly"), (2, "Yearly")]
promotion_eligibility = [(1, "Eligible"), (2, "Not Eligible")]
review_types = [(1, "Self"), (2, "Manager"), (3, "360 Review")]
review_statuses = [(1, "Completed"), (2, "Pending")]
review_locations = [(i, faker.city()) for i in range(1, 11)]
competency_categories = [(i, faker.word().title()) for i in range(1, 6)]
goal_categories = [(i, faker.word().title()) for i in range(1, 6)]
feedback_types = [(1, "Positive"), (2, "Negative"), (3, "Neutral")]
training_recommendations = [(i, f"Recommendation {i}") for i in range(1, 6)]
improvement_plans = [(i, f"Plan {i}") for i in range(1, 6)]
internal_promotions = [(1, "Yes"), (2, "No")]
initiative_participations = [(1, "Yes"), (2, "No")]
performance_preferences = [(1, "Teamwork"), (2, "Individual")]
mental_health_usage = [(1, "Yes"), (2, "No")]
cultural_fit = [(1, "High"), (2, "Medium"), (3, "Low")]
team_dynamics = [(1, "Strong"), (2, "Moderate"), (3, "Weak")]
feedbacks = [(i, faker.sentence()) for i in range(1, 21)]
engagement_levels = [(1, "High"), (2, "Medium"), (3, "Low")]
internal_transfer_statuses = [(1, "Yes"), (2, "No")]
mobility = [(1, "High"), (2, "Low")]
workplace_support = [(1, "High"), (2, "Low")]
policy_violations = [(1, "None"), (2, "Minor"), (3, "Major")]
compliance_training = [(1, "Completed"), (2, "Pending")]
career_paths = [(i, f"Career Path {i}") for i in range(1, 6)]
recruitment_channels = [(1, "Referral"), (2, "Job Portal"), (3, "Campus")]
projects = [(i, f"Project {i}") for i in range(1, 11)]
assets = [(i, f"Asset {i}") for i in range(1, 21)]
shifts = [(1, "Morning"), (2, "Evening"), (3, "Night")]
leave_types = [(1, "Sick"), (2, "Casual"), (3, "Earned")]
leave_statuses = [(1, "Approved"), (2, "Pending"), (3, "Rejected")]
attendance_statuses = [(1, "Present"), (2, "Absent"), (3, "Late")]
banks = [(i, faker.company()) for i in range(1, 6)]
trainers = [(i, faker.name()) for i in range(1, 11)]
training_types = [(1, "Online"), (2, "Offline")]
training_locations = [(i, faker.city()) for i in range(1, 11)]
exit_reasons = [(1, "Resigned"), (2, "Terminated"), (3, "Retired")]
days_worked = [(i, random.randint(200, 250)) for i in range(1, 13)]

# --------------------
# HELPERS
# --------------------
def random_date(start, end):
    return start + dt.timedelta(days=random.randint(0, (end - start).days))

def generate_employee(emp_id, existing_employees):
    dob = random_date(dt.date(1965, 1, 1), dt.date(2000, 12, 31))
    hire_date = random_date(dob + dt.timedelta(days=18*365), dt.date(2022, 1, 1))
    last_promo_date = random_date(hire_date, dt.date(2024, 1, 1))
    termination_date = random.choice([None, random_date(last_promo_date, dt.date(2025, 1, 1))])
    cert_date = random_date(hire_date, dt.date(2024, 1, 1))
    cert_expiry = cert_date + dt.timedelta(days=365)

    dept_id, dept_name = random.choice(departments)
    dept_employees = [e[0] for e in existing_employees if e[1] == dept_id]
    manager_id = random.choice(dept_employees) if dept_employees else None
    while manager_id == emp_id:
        manager_id = random.choice(dept_employees) if dept_employees else None

    row = [
        emp_id,
        faker.first_name(),
        faker.last_name(),
        random.choice(["M", "F"]),
        dob,
        hire_date,
        dept_id, dept_name,
        *random.choice(job_titles),
        *random.choice(employment_statuses),
        *random.choice(locations),
        *random.choice(education_levels),
        *random.choice(marital_statuses),
        *random.choice(nationalities),
        *random.choice(certifications),
        *random.choice(employment_types),
        random.randint(30000, 150000),
        random.randint(1000, 20000),
        random.randint(1, 240),
        cert_date,
        *random.choice(cert_status),
        *random.choice(training_programs),
        random.randint(1, 100),
        random.randint(50, 100),
        *random.choice(skill_categories),
        *random.choice(reviewer_roles),
        random.randint(50, 100),
        *random.choice(learning_paths),
        *random.choice(cert_providers),
        *random.choice(cert_levels),
        random.randint(50, 100),
        random.choice(["Yes", "No"]),
        cert_expiry,
        *random.choice(review_periods),
        *random.choice(promotion_eligibility),
        *random.choice(review_types),
        *random.choice(review_statuses),
        *random.choice(review_locations),
        random.randint(50, 100),
        *random.choice(competency_categories),
        *random.choice(goal_categories),
        *random.choice(feedback_types),
        *random.choice(training_recommendations),
        hire_date,
        termination_date,
        last_promo_date,
        random.randint(50, 100),
        random_date(hire_date, dt.date(2024, 1, 1)),
        random_date(hire_date, dt.date(2024, 1, 1)),
        faker.name(),
        random.randint(1, 50),
        *random.choice(improvement_plans),
        random.randint(0, 5),
        random.randint(1, 50),
        random.randint(0, 5),
        random.randint(0, 5),
        *random.choice(internal_promotions),
        *random.choice(initiative_participations),
        *random.choice(performance_preferences),
        *random.choice(mental_health_usage),
        *random.choice(cultural_fit),
        *random.choice(team_dynamics),
        *random.choice(feedbacks),
        random.randint(0, 30),
        *random.choice(engagement_levels),
        *random.choice(internal_transfer_statuses),
        *random.choice(mobility),
        *random.choice(workplace_support),
        *random.choice(policy_violations),
        *random.choice(compliance_training),
        *random.choice(career_paths),
        random.randint(1, 30),
        *random.choice(recruitment_channels),
        *random.choice(projects),
        *random.choice(assets),
        *random.choice(shifts),
        *random.choice(leave_types),
        *random.choice(leave_statuses),
        *random.choice(attendance_statuses),
        *random.choice(banks),
        *random.choice(trainers),
        *random.choice(training_types),
        *random.choice(training_locations),
        *random.choice(feedbacks),
        *random.choice(exit_reasons),
        *random.choice(days_worked),
        manager_id
    ]
    return row, dept_id

# --------------------
# HEADERS
# --------------------
headers = [
    "EmployeeID","FirstName","LastName","Gender","DateOfBirth","DateOfHire",
    "DepartmentID","Department","JobTitleID","JobTitle","EmploymentStatusID","EmploymentStatus",
    "LocationID","Location","EducationLevelID","EducationLevel","MaritalStatusID","MaritalStatus",
    "NationalityID","Nationality","CertificationID","CertificationName","EmploymentTypeID","EmploymentType",
    "BaseSalary","Bonus","TenureMonth","CertificationDate","CertificationStatusID","CertificationStatus",
    "TrainingProgramID","TrainingProgram","TrainingHours","TrainingScore","SkillCategoryID","SkillCategory",
    "ReviewerRoleID","ReviewerRole","SkillAssessmentScore","LearningPathID","LearningPath",
    "CertificationProviderID","CertificationProvider","CertificationLevelID","CertificationLevel",
    "TrainingFeedbackScore","RenewalRequired","RenewalQueDate","ReviewPeriodID","ReviewPeriod",
    "PromotionEligibilityID","PromotionEligibility","ReviewTypeID","ReviewType","ReviewStatusID","ReviewStatus",
    "ReviewLocationID","ReviewLocation","PerformanceScore","CompetencyCategoryID","CompetencyCategory",
    "GoalCategoryID","GoalCategory","FeedbackTypeID","FeedbackType","TrainingRecommendationID","TrainingRecommendation",
    "HireDate2","TerminationDate","LastPromotionDate","GoalAchievementPercent","ReviewApproveDate","ReviewSubmissionDate",
    "ReviewerName","StressLevelScore","ImprovementPlanID","ImprovementPlan","PromotionCount","TeamSize","WorkFromHomeDays",
    "RetentionScore","EngagementScore","InternalPromotionID","InternalPromotion","InitiativeParticipationID","InitiativeParticipation",
    "PerformancePreferenceID","PerformancePreference","MentalHealthSupportUsageID","MentalHealthSupportUsage",
    "CulturalFitID","CulturalFit","TeamDynamicsID","TeamDynamics","FeedbackID","Feedback","AbsenceDays","EngagementLevelID","EngagementLevel",
    "InternalTransferStatusID","InternalTransferStatus","MobilityID","Mobility","WorkplaceSupportLevelID","WorkplaceSupportLevel",
    "PolicyViolationID","PolicyViolation","ComplianceTrainingStatusID","ComplianceTrainingStatus","CareerPathID","CareerPath",
    "TotalWorkExperience","WorkExperienceID","RecruitmentChannelID","RecruitmentChannel","ProjectID","Project",
    "AssetID","Asset","ShiftID","Shift","LeaveTypeID","LeaveType","LeaveStatusID","LeaveStatus",
    "AttendanceStatusID","AttendanceStatus","BankID","Bank","TrainerID","TrainerName","TrainingTypeID","TrainingType",
    "TrainingLocationID","TrainingLocation","Feedback2ID","Feedback2","ExitReasonID","ExitReason","DaysWorkedID","DaysWorked",
    "ManagerID"
]

# --------------------
# WRITE CSV
# --------------------
with open(OUTPUT_FILE, mode="w", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    writer.writerow(headers)

    existing_employees = []
    for start in range(0, TOTAL_ROWS, CHUNK_SIZE):
        rows = []
        for i in range(start + 1, min(start + CHUNK_SIZE + 1, TOTAL_ROWS + 1)):
            row, dept_id = generate_employee(i, existing_employees)
            existing_employees.append((i, dept_id))
            rows.append(row)
        writer.writerows(rows)

print(f"✅ Dataset generated successfully: {OUTPUT_FILE}")
