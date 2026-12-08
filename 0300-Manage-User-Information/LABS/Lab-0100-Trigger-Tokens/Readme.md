# Lab: Create an Instant Flow Using Trigger Tokens

**Course:** PL-7002 – Create and Manage Automated Processes by Using Power Automate  
**Duration:** 30–40 minutes  
**Type:** Hands-on Lab

## Objective

Create an instant cloud flow that uses information automatically provided by a mobile device, including location, date, time, and user information.

The flow will send an email containing the available information to the user who executes it.

By completing this lab, you will learn to:

- Create an instant cloud flow.
- Use trigger tokens and dynamic content.
- Access device information from Power Automate Mobile.
- Test a flow and inspect its results.
- Identify missing or unavailable values.

## Prerequisites

- Access to Microsoft Power Automate.
- Access to Office 365 Outlook.
- Power Automate Mobile installed on an Android or iOS device.
- Permission to access the device's location.
- An organizational email account.

---

## Part 1: Create the Instant Cloud Flow

### Step 1: Create a new flow

1. Open [Power Automate](https://make.powerautomate.com).
2. Select **Create**.
3. Select **Instant cloud flow**.
4. Enter the following flow name:

   `Device Information Report`

5. Select **Manually trigger a flow**.
6. Select **Create**.

### Step 2: Add an email action

1. Below the trigger, select **+** to add an action.
2. Search for **Office 365 Outlook**.
3. Select **Send an email (V2)**.
4. Configure the action:

   - **To:** Your own email address.
   - **Subject:** Device Information Report

**Important:** Always use your own email address. Do not send the report to other users or distribution lists.

### Step 3: Add trigger tokens to the email

In the **Body** field, create the following report:

**Device Information Report**

**Location Information**

- City:
- Country/Region:
- Full Address:
- Latitude:
- Longitude:
- Postal Code:
- State:
- Street:

**Date and Time**

- Timestamp:
- Date:

**User Information**

- User Name:
- User Email:

For each field:

1. Place the cursor after the corresponding label.
2. Open **Dynamic content** using the lightning bolt icon.
3. Search for the corresponding trigger token.
4. Select the token to insert it.

Use the following tokens:

| Field | Trigger token |
|---|---|
| City | City |
| Country/Region | Country/Region |
| Full Address | Full address |
| Latitude | Latitude |
| Longitude | Longitude |
| Postal Code | PostalCode |
| State | State |
| Street | Street |
| Timestamp | Timestamp |
| Date | Date |
| User Name | User name |
| User Email | User email |

**Note:** The available tokens depend on the trigger and the environment. If a token is not displayed, do not replace it with an unrelated field. Record which tokens are unavailable and continue with those that can be selected.

### Step 4: Save the flow

1. Select **Save**.
2. Verify that the flow was saved successfully.

---

## Part 2: Execute the Flow from a Mobile Device

### Step 1: Open Power Automate Mobile

1. Open **Power Automate Mobile**.
2. Sign in using your organizational account.
3. Verify that you are using the environment where the flow was created.
4. Navigate to your instant flows.
5. Locate **Device Information Report**.

### Step 2: Run the flow

1. Select **Device Information Report**.
2. If prompted, allow Power Automate to access your device's location.
3. Select **Run Flow**.
4. Wait for the execution to complete.

### Step 3: Review the email

1. Open Outlook.
2. Locate the email with the subject **Device Information Report**.
3. Review the information included in the message.

Answer the following questions:

1. Which location fields contain information?
2. Are Latitude and Longitude available?
3. Does Full Address contain a complete address?
4. Are Date and Timestamp populated?
5. Are User Name and User Email correct?
6. Are any fields empty or unavailable?

### Step 4: Inspect the execution

1. Return to Power Automate in your browser.
2. Open **My flows**.
3. Select **Device Information Report**.
4. Open the execution history.
5. Select the most recent execution.
6. Inspect the trigger outputs and the **Send an email (V2)** action.

Compare the information received by the trigger with the information displayed in the email.

**Expected result:** The flow sends an email to your own account containing the information available from the device. Some location fields may be empty or unavailable.

---

# Appendix: Handle Missing Trigger Token Values

**Optional Exercise**

## Objective

Modify the existing flow to display **"Not available"** when a trigger token does not contain a value.

This exercise introduces Power Automate expressions and basic handling of missing data.

## Step 1: Open the existing flow

1. Open [Power Automate](https://make.powerautomate.com).
2. Select **My flows**.
3. Open **Device Information Report**.
4. Select **Edit**.
5. Expand **Send an email (V2)**.

Do not create a new flow.

## Step 2: Inspect a trigger token

Before modifying the email, identify the internal property used by the token.

1. Open a successful execution from the flow's run history.
2. Expand **Manually trigger a flow**.
3. Inspect the trigger outputs.
4. Identify the property corresponding to the token you want to modify.

The displayed token name and its internal property name may be different.

## Step 3: Replace a token with an expression

Return to the flow editor.

1. Locate the **City** field in the email body.
2. Remove the existing City token.
3. Place the cursor after **City:**.
4. Open the expression editor using **fx**.
5. Enter an expression using the actual property name identified in the previous step.

For example, if the trigger output contains a property named `city`, use:

```text
if(empty(triggerBody()?['city']), 'Not available', triggerBody()?['city'])
```

6. Insert the expression into the email body.

**Important:** `city` is an example property name. Verify the actual property before using the expression.

### Understanding the expression

The expression uses two functions:

- **empty():** Checks whether a value is empty or null.
- **if():** Returns one value when the condition is true and another when it is false.

If the value is missing, the expression returns:

`Not available`

Otherwise, it returns the original value.

## Step 4: Apply the same logic to other fields

Repeat the procedure for other tokens that may contain missing values.

For each field:

1. Identify its internal property name.
2. Remove the original dynamic content token.
3. Insert an expression using **if()** and **empty()**.
4. Preserve the original field label.

Do not assume that every token uses the same internal naming convention.

## Step 5: Save and test

1. Select **Save**.
2. Open Power Automate Mobile.
3. Run **Device Information Report** again.
4. Open the new email.
5. Compare the results with the first execution.

### Questions

1. Which fields originally contained empty values?
2. Did the expressions replace those values with "Not available"?
3. What is the difference between using dynamic content directly and using an expression?
4. Why is it important to handle missing information in automated processes?

---

## Conclusion

In this lab, you created an instant cloud flow that collects information from a mobile device and sends it by email.

You explored how Power Automate uses trigger tokens to access information such as location, date, time, and user identity.

In the optional appendix, you enhanced the existing flow by introducing expressions to handle missing values.

**Key takeaway:** Dynamic content allows flows to use information available at execution time, while expressions provide additional control over how that information is processed.
