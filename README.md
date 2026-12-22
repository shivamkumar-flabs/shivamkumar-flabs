<img src="assets/banner.png" alt="Shivam Kumar. I build software for diagnostic labs, from the front desk to the signed report." width="100%">

Hi, I'm Shivam, a full-stack developer from Delhi. I'm building **Ojas1**, a cloud SaaS for diagnostic and pathology labs.

**[See the live site](https://healjour-next.vercel.app)**

## Ojas1

A lab runs on a chain of small steps: register the patient, bill, collect the sample, enter results, approve, send the report. Ojas1 keeps the whole chain in one place, for a single lab or many branches.

| Registration to report | Money | Partners and control |
| --- | --- | --- |
| Patient registration and barcoded samples | Bills, part payments, refunds, discounts | Portals for doctors and collection centres |
| Result entry with pathologist approval | Referral commission and settlement | B2B clients with their own rate lists |
| Culture, histopathology and allergy report formats | Day-wise financial analysis | Staff roles and a log of every change |
| Analyser interfacing and turnaround tracking | Statements for corporate clients | Developer API with signed webhooks |

<table>
  <tr>
    <td width="50%"><img src="assets/dashboard.png" alt="Dashboard with today's patients, collection and pending tests"></td>
    <td width="50%"><img src="assets/patients.png" alt="Patient list with bill, sample and report status"></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/pathology.png" alt="Pathology worklist with results and approval"></td>
    <td width="50%"><img src="assets/tests.png" alt="Test list with price and turnaround time"></td>
  </tr>
</table>

<sub>New interface, in development. All patients shown are demo data. The code is private.</sub>

## Built with

**Front end:** TypeScript, React, Next.js, Tailwind CSS<br>
**Back end:** Node.js, Express, MongoDB, Zod<br>
**Delivery:** Vercel, Docker, GitHub Actions

## Working on now

- Matching a lab's own test list to the master list automatically
- Species-wise reference ranges for veterinary labs
