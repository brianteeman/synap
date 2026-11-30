# Joomla Certification – High-Level Overview

## 1. The certification website

[certification.joomla.org](https://certification.joomla.org) will be the central website for Joomla certification.

It will be used to:

- Promote the available certification exams and explain what they cover.
- Sell exams directly to individuals.
- Allow organisations to purchase exams in bulk and distribute access vouchers to their candidates.
- Provide a public directory of certified users, showing those who have passed, the language variant of the exam and the month they achieved certification.

The website will also be the starting point for candidates to register, purchase an exam and access their certification information.

## 2. Registration and identity

Registration will use the Joomla Identity portal. Roland has already confirmed that he can help with setting this up.

Using Joomla Identity means candidates will not need to create yet another username and password for a separate website. They will use their existing Joomla Identity account to access the certification process.

It also opens up the possibility of recording the candidate's certification in their Joomla Identity profile.

## 3. Registration and payment

Exam products, checkout, orders, pricing and voucher coupons will be managed using J2Commerce, with Stripe handling payment processing.

Candidates can purchase an exam directly, or redeem a voucher supplied by an organisation that has purchased exams in bulk.

Following successful payment, or redemption of a valid voucher:

- Joomla creates the candidate's account on Synap, the examination platform.
- The candidate is assigned to the appropriate exam and language.
- A unique exam attempt and personalised access link are generated.
- Joomla sends the candidate their exam access details by email.

All candidate communications will be handled by Joomla rather than Synap.

## 4. Taking the exam

The examination takes place on [joomla.synap.ca](https://joomla.synap.ca), using a branded experience designed specifically for Joomla certification.

Each exam consists of 60 questions selected from a question bank of more than 150 questions.

The examination will be available in six languages:

- English
- French
- Dutch
- Italian
- German
- Spanish

Candidates will take the exam in the language they selected during registration.

## 5. Exam results

Once the candidate completes the exam, Synap reports the result back to Joomla.

Where the result is released immediately, the candidate is informed whether they have passed or failed and is returned to the Joomla certification website.

If Synap requires a proctor review, the candidate is informed that their result is pending review and will be communicated once that review has been completed.

### If the candidate fails

Candidates who fail will be shown their score and given a voucher offering a discounted retake.

They can use this voucher to register for another attempt without having to pay the full examination fee again.

### If the candidate passes

Candidates who pass will be shown their score and provided with a link to claim their unique, personalised Holopin badge.

Successful candidates will also be added to the public directory of certified Joomla users, subject to the relevant publication and privacy arrangements.

The directory will show the candidate's name, the language variant of the exam they passed and the month they achieved certification.

## 6. The overall process

The complete candidate journey is:

1. Candidate visits certification.joomla.org.
2. Candidate registers using their Joomla Identity account.
3. Candidate selects and purchases an exam through J2Commerce, or redeems an organisation's voucher.
4. Joomla creates the candidate and their exam attempt in Synap.
5. Joomla emails the candidate their exam access details.
6. Candidate takes the exam on the branded Joomla Synap portal.
7. Synap reports the result to Joomla.
8. Candidate receives their result and is returned to the Joomla certification website.
9. If unsuccessful, the candidate receives a discounted retake voucher.
10. If successful, the candidate receives their score and Holopin badge claim link, and is added to the certified-user directory.

## 7. The services involved

| Service | Responsibility |
|---|---|
| certification.joomla.org | Public certification website, registration, exam sales and certified-user directory |
| Joomla Identity | Candidate authentication and identity |
| J2Commerce | Exam products, checkout, orders, pricing and voucher coupons |
| Stripe | Payment processing |
| Joomla | Orchestration of registration, exam creation, emails, results and certification records |
| Synap | Examination delivery, marking and result notifications |
| Holopin | Personalised digital certification badges |

The intention is to keep the candidate experience centred on Joomla. J2Commerce manages exam products, checkout, orders and voucher coupons; Stripe handles payments; Synap provides the examination platform; and Holopin provides the digital badge. Joomla remains responsible for orchestrating the overall certification process.
