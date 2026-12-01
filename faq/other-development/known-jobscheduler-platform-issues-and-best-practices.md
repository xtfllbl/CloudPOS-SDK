# Known JobScheduler Platform Issues and Best Practices

{% hint style="info" %}
Intended audience: Third-party application developers who use JobScheduler or WorkManager to schedule background tasks on WizarPOS terminals.
{% endhint %}

{% hint style="info" %}
Purpose: This document describes a known Android 14 JobScheduler system defect, its potential impact, and the recommended usage practices and precautions.
{% endhint %}

&#x20;

### 1. Symptoms

&#x20;

The following issues have been observed on some terminals running Android 14:

&#x20;

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Symptom</td><td valign="top">Potential impact</td></tr><tr><td valign="top">Duplicate job execution</td><td valign="top">The same scheduled job is executed twice after a device reboot, particularly after an unexpected power loss and reboot.</td></tr><tr><td valign="top">A continuously growing number of jobs</td><td valign="top">As abnormal reboots accumulate, the number of jobs may double repeatedly.</td></tr><tr><td valign="top">Application crashes when scheduling jobs</td><td valign="top">The number of jobs may eventually exceed the system limit of 150 jobs per application.</td></tr><tr><td valign="top">Increasing device slowdown</td><td valign="top">A growing number of jobs increases the load on the system scheduling service and may eventually cause the device to reboot.</td></tr></tbody></table>

&#x20;

The following error may occur when the job limit is exceeded:

&#x20;

{% code overflow="wrap" %}
```
// text
IllegalStateException: Apps may not schedule more than 150 distinct jobs

```
{% endcode %}

&#x20;

### 2. Root Cause and Official Patches

&#x20;

This is a known system defect in Android 14. After an unexpected power loss and subsequent reboot, the system may load the same job multiple times, resulting in duplicate jobs. This defect originates in the system platform and is not caused by improper API usage by the application.

&#x20;

Google has released official patches. A complete resolution requires a system firmware update that includes the relevant patches:

&#x20;

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Patch</td><td valign="top">Purpose</td></tr><tr><td valign="top"><a href="https://android.googlesource.com/platform/frameworks/base/+/b74d32fa71cb6ebd6260483e33692d2833817183">Avoid loading duplicate jobs</a></td><td valign="top">Deduplicates jobs when loading them, retaining only one copy of each job.</td></tr><tr><td valign="top"><a href="https://android-review.googlesource.com/q/I28a180e2b24357219d34be6a22c785311be6e72e">Skip irrelevant files when loading jobs from disk</a></td><td valign="top">Skips temporary and backup files when loading jobs.</td></tr></tbody></table>

&#x20;

Related Google issue tracker IDs:

&#x20;

• 289062813

• 296890885

• 305169670

&#x20;

### 3. Affected Scope

&#x20;

• The issue has currently been confirmed only on Android 14 firmware that does not include the official fixes listed above.

• No similar issue reports have been identified on other Android versions.

• Terminals running firmware that includes the fixes are not affected.

• WizarPOS has integrated the official fixes into its new firmware.

• Some earlier terminals may continue to run unpatched firmware because customers do not want to update or have difficulty updating their firmware. Applications running on these terminals should use the mitigation measures described in the next section.&#x20;

{% hint style="success" %}
The preferred solution is to upgrade to firmware that includes the official fixes. After the firmware is fixed, application-side cleanup logic added specifically to mitigate this issue can be removed.
{% endhint %}

&#x20;

### 4. Best Practices: How to Prevent This Issue

&#x20;

On unpatched firmware, applications can use either of the following approaches to prevent duplicate jobs from remaining in the system.

&#x20;

#### 4.1 Option 1: Cancel and Recreate Jobs on Every Application Startup (Recommended)

&#x20;

When the application starts, call JobScheduler.cancelAll() to cancel all jobs belonging to the application, and then schedule the required jobs again. Even if the system has loaded multiple copies of the same job, this cleanup and rescheduling process leaves only the required set of jobs.

&#x20;

The cleanup and rescheduling operation can be performed at the following times:

&#x20;

• In Application.onCreate.

• When receiving the BOOT\_COMPLETED broadcast. This approach requires the RECEIVE\_BOOT\_COMPLETED permission.

&#x20;

{% code overflow="wrap" %}
```java
// java
JobScheduler scheduler = context.getSystemService(JobScheduler.class);

// Cancel all jobs belonging to this application, including outdated and duplicate copies,
// and then schedule the required jobs again.
scheduler.cancelAll();
scheduleMyJobs(context);

```
{% endcode %}

&#x20;

{% hint style="warning" %}
• cancelAll() applies only to the calling application. It cannot and should not affect other applications.
{% endhint %}

{% hint style="warning" %}
• cancelAll() resets the scheduling windows of periodic jobs.
{% endhint %}



#### 4.2 Option 2: Use Non-Persisted Jobs

&#x20;

When scheduling jobs, do not call setPersisted(true). Instead, retain the default setPersisted(false) behavior.

&#x20;

Non-persisted jobs are not written to the system's persistent storage files. The system therefore does not restore these jobs after a device reboot, preventing duplicate copies from being loaded. The application must schedule the required jobs again on every startup or when receiving the BOOT\_COMPLETED broadcast.&#x20;

{% hint style="warning" %}
The trade-off is that jobs are not automatically restored by the system after a device reboot. The application must control when the jobs are restored.
{% endhint %}

&#x20;

#### 4.3 WorkManager Users

&#x20;

On API level 23 and above, WorkManager still uses JobScheduler for scheduling and is therefore also affected by this system defect.

&#x20;

You can apply the same principle as Option 1: call WorkManager.cancelAllWork() when the application starts to cancel all existing work, and then enqueue the required work again.

&#x20;

### 5. Official API References

&#x20;

• [JobScheduler API](https://developer.android.com/reference/android/app/job/JobScheduler): Job scheduling and cancellation APIs, the limit of 150 jobs per application, and restrictions on high-frequency scheduling.

• [JobInfo.Builder API](https://developer.android.com/reference/android/app/job/JobInfo.Builder): Job configuration APIs, including setPersisted and setPeriodic.

• [Android 14 behavior changes](https://developer.android.com/about/versions/14/behavior-changes-14): New requirements for the onStartJob and onStopJob callbacks. These callbacks must return within a few seconds; otherwise, an ANR may be triggered.

• [Optimize battery usage with task scheduling APIs](https://developer.android.com/develop/background-work/background-tasks/optimize-battery): Recommendations for selecting constraints and combining tasks.

• [Manage work with WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/manage-work): Unique work scheduling, which helps prevent duplicate work from being enqueued.
