---
title: Writing your own flash intel alert template in zsazsa
date: 2027-01-01
author: lacrimae0rerum
summary: Three people report the same payroll email. Build a Markdown template that tells the SOC what to check and leaves the findings to the analyst.
status: published
---

Three people forward the same email to your SOC. It asks them to sign in to view their payslip. How many people received it? Did anyone follow the link?

You have three reports. You don't yet have three clicks, let alone three compromised accounts.

When you write a flash intel alert about a suspicious email, the first checks are often the same. The answers change with every message. In this walkthrough we'll put the checks in a reusable Markdown file and leave the findings to the analyst.

## Step 1: Try the example that comes with zsazsa

Go to **Products → Flash intel alerts** and select **New flash intel alert**. Under **Start from a template**, choose **Credential leak** and click **Apply template**.

![The Credential leak template has filled in the bottom line and the action required. The analyst's title is unchanged.](assets/img/blog/flash-intel-credential-leak.png)

Look at **Bottom line up front**. The example asks you to verify whether the credentials are valid. It doesn't say anyone has used them. That's a useful distinction to keep when you write your own template.

You can edit everything the template adds. It needs no AI service. For this exercise, leave the example without saving and start with a fresh form in step 3.

## Step 2: Write a template for a suspicious email

Create a UTF-8 file called `suspicious-email.md`. Here is the whole file:

```markdown
# Suspicious email

## Action required

Check who received the email and whether anyone followed the link.

## Immediate actions

Trace the message ID in the mail gateway.
Check which copies reached an inbox and which were quarantined.
Check whether a person or an automated scanner opened the link.

## Intelligence gaps

For **[[title]]**:

- How many mailboxes received the message?
- Is there evidence that anyone entered credentials?
```

The first line gives the template its name in the list. It doesn't set the alert title. We've deliberately left out `## Summary`. That way the person writing the alert has to describe what the reports actually say.

Save the file in the directory that matches your installation:

- **From source:** `zsazsatemplates/flash_intel/`
- **Docker:** `docker/volumes/templates/flash_intel/` on the host.

If you're upgrading an existing Docker installation, run `docker/setup.sh` again or make sure `docker/volumes/templates` exists and is writable by UID 1000 before starting the containers. Otherwise Docker may create it as root and the example won't be copied.

## Step 3: Try it on the payroll email

Open **New flash intel alert** again. zsazsa reads the files each time you open a new form, so there's no need to restart it.

1. Enter **Payroll email reported by three staff members** as the **Title**.
2. In **Bottom line up front**, write: “Three staff members forwarded an email asking them to sign in to view their payslip. We don't yet know how many copies reached inboxes.”
3. Select **Suspicious email** and click **Apply template**.

Your two sentences are still there. Under **Recommended actions → Immediate (0–24h)** you'll find the three checks. Scroll down to **References and feedback → Intelligence gaps**. The first line now reads:

> For **Payroll email reported by three staff members**:

`[[title]]` copies the title at the time you apply the template. It's the only placeholder. If the title is blank, zsazsa skips the fields that need it. Enter a title and apply the template again. If you later change the title, edit the copied text too.

Try deleting the contents of **Action required** and applying the template again. The field stays empty. zsazsa fills only empty text fields you haven't edited, so it also respects a deliberate deletion.

## What else can you put in the file?

Use at least one of these headings. Spell each one as shown and use it only once.

| Heading | What to put underneath |
| --- | --- |
| `## Summary` | Markdown for **Bottom line up front** |
| `## Action required` | One line |
| `## Immediate actions` | One action per line, without bullets |
| `## Near-term actions` | One action per line, without bullets |
| `## Intelligence gaps` | Markdown, including lists of questions |
| `## TLP` | `clear`, `green`, `amber`, `amber+strict` or `red` |

A template can raise the TLP, never lower it. For example, if a source event is TLP:AMBER, a template with `green` cannot bring the alert down to TLP:GREEN. With or without a template, zsazsa checks the source events again when you save or submit a new alert.

If the template doesn't appear, check the application log. zsazsa skips files with unknown, empty or repeated sections, unsupported placeholders or a size over 64 KiB. Compare your file with [the Credential leak example](https://github.com/zsazsa-project/zsazsa/blob/main/zsazsatemplates/flash_intel/credential-leak.md).

## Before you send the alert for review

Suppose the mail team now confirms that 12 copies reached inboxes. The only recorded visit to the link came from the mail gateway's scanner. Replace the original bottom line with what you know:

> Twelve mailboxes received the payroll email. Three recipients reported it. The mail gateway recorded one automated scan of the link. We have no evidence so far that a recipient followed it.

Remove the question about delivery from **Intelligence gaps**. Keep the question about credentials open until you can answer it.

Everyone who creates alerts on this installation can use the template. Keep the numbers, addresses and message IDs in the alert. The next analyst needs the questions, not yesterday's answers.
