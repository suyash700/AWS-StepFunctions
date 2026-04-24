<img width="1919" height="919" alt="Screenshot 2026-04-24 181157" src="https://github.com/user-attachments/assets/f44c8103-b97a-4efc-ba59-965b628daa98" /># 🚀 AWS Step Functions Practical – IAM Policy Automation

## 📌 Overview

This project demonstrates how to use **AWS Step Functions + Lambda + IAM** to automatically:

* Detect users with **FullAccess policies**
* Replace them with **ReadOnly access**
* Enforce **security best practices**

---

## 🧠 Architecture

```
Step Functions → Lambda → IAM
```

* **Step Functions**: Orchestrates workflow
* **Lambda**: Executes IAM actions
* **IAM**: Manages user permissions

---

## ⚙️ Prerequisites

* AWS Account
* IAM permissions to create:

  * Lambda functions
  * Step Functions
  * IAM roles & policies

---

# 🔹 Step 1: Create Lambda Function

1. Go to **AWS Lambda Console**
2. Click **Create Function**
3. Choose:

   * Runtime: Python
4. Create a new role (basic execution role)

 <img width="1919" height="914" alt="Screenshot 2026-04-24 180326" src="https://github.com/user-attachments/assets/14bc2633-1ca4-4f16-852a-91a4e1213e72" />

<img width="1919" height="919" alt="Screenshot 2026-04-24 181157" src="https://github.com/user-attachments/assets/5d0be278-e491-4f30-bbbf-5d903fc1e629" />


---

## ✏️ Lambda Code

```python
import boto3

def lambda_handler(event, context):
    iam = boto3.client('iam')

    user_name = event['UserName']
    full_arn = event['PolicyArn']

    # Detach FullAccess policy
    iam.detach_user_policy(
        UserName=user_name,
        PolicyArn=full_arn
    )

    # Attach ReadOnlyAccess policy
    iam.attach_user_policy(
        UserName=user_name,
        PolicyArn="arn:aws:iam::aws:policy/ReadOnlyAccess"
    )

    return {
        "message": f"Replaced FullAccess with ReadOnly for {user_name}"
    }
```

<img width="1918" height="917" alt="Screenshot 2026-04-24 184136" src="https://github.com/user-attachments/assets/3591735e-6a50-4f50-9f17-3be56d35f0c0" />


---

# 🔹 Step 2: Configure IAM Role for Lambda

Attach **least privilege policy**:

```json
{
  "Effect": "Allow",
  "Action": [
    "iam:DetachUserPolicy",
    "iam:AttachUserPolicy",
    "iam:ListAttachedUserPolicies"
  ],
  "Resource": "arn:aws:iam::<ACCOUNT_ID>:user/*"
}
```



---

# 🔹 Step 3: Create IAM Role for Step Functions

1. Go to **IAM → Roles**
2. Create role for:

   * **Step Functions**
3. Attach permissions:

   * Invoke Lambda
   * Access IAM (if needed)

   <img width="1915" height="925" alt="Screenshot 2026-04-24 181514" src="https://github.com/user-attachments/assets/597cdac9-0d87-4268-86d8-54222e5ffd2b" />

   <img width="1918" height="917" alt="image" src="https://github.com/user-attachments/assets/29242839-8fd9-421c-9937-09cc1e33d29a" />

  

---

# 🔹 Step 4: Create Step Function

1. Go to **AWS Step Functions**
2. Click **Create State Machine**
3. Choose:

   * Standard workflow

     
<img width="1918" height="917" alt="image" src="https://github.com/user-attachments/assets/964b69ec-114f-4f7f-ac5b-8a2ddbb6341f" />

---

## 🔁 State Machine Definition

```json
{
  "StartAt": "ListUserPolicies",
  "States": {
    "ListUserPolicies": {
      "Type": "Task",
      "Parameters": {
        "UserName.$": "$.UserName"
      },
      "Resource": "arn:aws:states:::aws-sdk:iam:listAttachedUserPolicies",
      "ResultPath": "$.PolicyData",
      "Next": "FilterFullAccess"
    },
    "FilterFullAccess": {
      "Type": "Map",
      "ItemsPath": "$.PolicyData.AttachedPolicies",
      "Parameters": {
        "PolicyArn.$": "$$.Map.Item.Value.PolicyArn",
        "PolicyName.$": "$$.Map.Item.Value.PolicyName",
        "UserName.$": "$.UserName"
      },
      "Iterator": {
        "StartAt": "CheckIfFullAccess",
        "States": {
          "CheckIfFullAccess": {
            "Type": "Choice",
            "Choices": [
              {
                "Variable": "$.PolicyName",
                "StringMatches": "*FullAccess*",
                "Next": "ReplaceWithReadOnly"
              }
            ],
            "Default": "Pass"
          },
          "ReplaceWithReadOnly": {
            "Type": "Task",
            "Resource": "arn:aws:lambda:<REGION>:<ACCOUNT_ID>:function:step-function-lambda",
            "End": true
          },
          "Pass": {
            "Type": "Pass",
            "End": true
          }
        }
      },
      "End": true
    }
  }
}
```

<img width="1912" height="905" alt="Screenshot 2026-04-24 182033" src="https://github.com/user-attachments/assets/07beb105-887e-402c-837b-7b69c15d7274" />

<img width="1917" height="920" alt="Screenshot 2026-04-24 182121" src="https://github.com/user-attachments/assets/f6a769bb-d0c7-4163-9d97-4be9677de712" />

---

# 🔹 Step 5: Create Test IAM User

1. Go to **IAM → Users**
2. Create user:

   * Example: `test-user`
3. Attach:

   * `AdministratorAccess` or `FullAccess` policy

<img width="1919" height="907" alt="Screenshot 2026-04-24 182347" src="https://github.com/user-attachments/assets/5394958e-9ce9-4045-8c7d-69909edc26f7" />


---

# 🔹 Step 6: Execute Step Function

1. Go to **Step Functions**
2. Click **Start Execution**
3. Input:

```json
{
  "UserName": "test-user"
}
```
<img width="1919" height="910" alt="Screenshot 2026-04-24 182547" src="https://github.com/user-attachments/assets/0e1095a9-e2c7-44f4-bbbf-120907c82e98" />


<img width="1919" height="925" alt="Screenshot 2026-04-24 183325" src="https://github.com/user-attachments/assets/6b844bfd-8c53-4e20-85ab-5c6c1130fdf4" />

<img width="1917" height="917" alt="Screenshot 2026-04-24 183339" src="https://github.com/user-attachments/assets/e359de18-c02e-467c-b625-8af30f22e90c" />


---

# 🔹 Step 7: Output Verification

### ✅ Before Execution

* User has **FullAccess / Admin policy**

  <img width="1919" height="907" alt="Screenshot 2026-04-24 182347" src="https://github.com/user-attachments/assets/8f1f9435-f3e2-412a-bc5c-2e06edd1800e" />


### ✅ After Execution

* FullAccess policy removed
* **ReadOnlyAccess applied**

<img width="1918" height="917" alt="Screenshot 2026-04-24 184136" src="https://github.com/user-attachments/assets/ecad52fd-9dbe-48ad-92cd-210713b1e9ca" />

---

# 🎯 Key Learnings

* AWS Step Functions orchestration
* IAM policy automation
* Lambda integration with IAM
* Map & Choice states usage
* Least privilege security model

---

# ⚠️ Issues Faced & Fixes

### ❌ Cross Account Error

* Cause: Wrong Lambda ARN
* Fix: Use correct account ARN

---

### ❌ Access Denied (IAM)

* Cause: Missing permissions
* Fix: Added:

  * `iam:DetachUserPolicy`
  * `iam:AttachUserPolicy`

---

# 🚀 Future Improvements

* Remove Lambda (use direct AWS SDK integration)
* Add API Gateway trigger
* Convert to AWS SAM template
* Add logging & monitoring

---

# 👨‍💻 Author

**Suyash Dahitule**

---
