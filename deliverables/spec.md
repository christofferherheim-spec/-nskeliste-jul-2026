This is a first product spec for a secondary module in Optio. It describes a company-run liquidity window where employees and early shareholders can sell part of their holding to buyers the company has approved. It builds on the research paper "Making private-company secondaries work in Europe" and should be read as a starting point for Product, Legal and OFS to react to.
{: .lead}

## Problem

Employees and early investors in our private clients hold shares and options they can't sell. The usual way out is an exit, and exits are taking longer. When a secondary does happen today it's a one-off project run by lawyers over email, and our part of it (register, exercise, tax reporting) is partly manual.

Companies say no to secondaries mainly because they don't want unknown shareholders and they don't want to lose control of price and timing. Buyers hold back because each deal is small, the information is thin and the process is different every time. So the module has to make a secondary safe and cheap enough for a board to approve, and predictable enough for a fund to bother with tickets that are small by their standards.

## What we are building

A liquidity window is a time-boxed sale that the company opens, on terms the board sets. The company decides who may sell, who may buy, how much and at what price range. Buyers come from a pool that Optio and the company have qualified in advance. Sellers elect how much to sell inside their limit. When the window closes, the board approves the result, documents are signed in the platform, money moves, and the share register and cap table update from the same transaction.

Optio runs the process and keeps the records. We don't buy shares, we don't set the price and we don't advise sellers or buyers on whether to trade. Capital, price and investment judgement come from partners.

Some things are deliberately left out of the first version. There is no open order book, no continuous trading and no retail buyers, and employees can't list shares for sale on their own initiative. Each of those would move us towards operating a trading venue, and they are also the things boards dislike.

## Roles

| Role | Who | What they do in the module |
|---|---|---|
| Company | Board, CEO or CFO, company admin | Opens the window and sets the terms. Approves the buyer list, the price and the final allocation. Signs off the DD pack. Waives or runs the right of first refusal. Approves the transfers. |
| Seller | Employees, former employees, founders, angels and early investors who are on the register or hold vested options | Sees an offer, reads the information pack, chooses how much to sell within the limit, signs, receives cash and a tax statement. |
| Buyer | Pre-qualified professional investors such as secondary funds, minority PE, family offices and existing investors | Onboards once with Optio. Is invited to specific windows by the company. Signs an NDA, reads the DD pack, submits a price and an amount, signs, pays, and signs up to the shareholders' agreement. |
| Optio | Platform and operations | Runs the workflow, eligibility, documents, signing, register update and reporting. Qualifies buyers (KYC and investor status). Gives the company a standard process and a standard pack. |
| Capital partner | Funds with a mandate to buy secondaries | Commits to look at windows that fit their criteria, gives price indications early, and can act as anchor buyer so a window isn't opened without demand. |
| Regulated partner | OFS (our Malta investment firm) or an external investment firm, plus a bank for escrow | Carries any step that needs a licence: receiving and passing on orders where that applies, holding client money, nominee holdings. |
| Advisers | The company's law firm, a valuation provider, tax advisers | Review the templates for the company, provide the valuation report used as price reference, confirm tax treatment. |

## The flow from opening to register update

| Step | What happens | Who | In the system |
|---|---|---|---|
| 0. Readiness | Check the articles and shareholders' agreement for transfer restrictions, consent and right of first refusal. Confirm the register in Optio is the legal register or reconciled to it. | Company, Optio | Readiness checklist per company, with transfer rules stored as structured data |
| 1. Configure | Board sets the terms: who can sell, limits, price range, buyers, timetable, fees. | Company | Window set-up wizard, board resolution generated from the settings |
| 2. Soft-sound buyers | Company picks buyers from the pool. They get a teaser under NDA and give a non-binding price and amount. | Company, buyers | Buyer invitations, NDA signing, indication form |
| 3. DD pack | Company completes the standard pack. Buyers get access for a fixed period, with a Q&A log. | Company, buyers | Data room with access log and watermarking |
| 4. Price | Buyers submit binding offers inside the range. The board fixes one price for the window. | Buyers, company | Offer form, board approval step |
| 5. Seller election | Eligible sellers get the offer, the information notice and a personal calculation of proceeds and estimated tax. They elect an amount. Typical period is two to three weeks. | Sellers | Participant portal, election form, option exercise linked to the sale |
| 6. Allocation | If sellers offer more than buyers want, scale back by the rule the board chose. If less, buyers are scaled back or the window is extended. | Optio, company | Allocation engine, allocation report |
| 7. ROFR and approval | Existing holders with a right of first refusal either waive or take up. The board approves the transfers and the new shareholders. | Company, existing shareholders | Waiver collection, ROFR notice and deadline tracking, board approval |
| 8. Signing | Sellers and buyers sign the transfer agreement. Buyers sign the adherence to the shareholders' agreement. | Sellers, buyers | Document generation and e-signing |
| 9. Payment | Buyers pay into an escrow or client account. Funds are released to sellers net of exercise price and any withholding when all conditions are met. | Buyers, regulated partner | Payment instructions, reconciliation, release approval |
| 10. Register | Share register and cap table are updated. Exercised options are closed. Notices of the new holdings go out. | Optio | One transaction posts to register, cap table and plan records |
| 11. Reporting | Sellers get a transaction statement. The company gets the payroll and tax reporting files and a close-out report. | Optio | Tax and payroll reports per country, audit trail |

A first window should take six to eight weeks from board decision to updated register. Most of that is the seller election period and any right of first refusal deadline in the articles. In a Norwegian AS without other rules in the articles, board consent and the shareholders' right of first refusal each have up to two months to run, which is why the default is to collect consent and waivers before the window opens.

## Company controls

The company keeps the controls below. The defaults are what I would start with, and each one can be changed per window.

| Control | Options | Default |
|---|---|---|
| Who can sell | By group (current employees, leavers, founders, investors), by tenure, by plan, by named person | Current employees with at least two years' tenure, plus named early investors |
| What can be sold | Shares only, or vested options with exercise at settlement | Shares and vested options |
| Limit per seller | Percentage of vested holding, and a cap in amount | 20% of vested holding |
| Size of the window | Maximum percentage of share capital and maximum amount | 5% of share capital |
| Who can buy | Named buyers from the pool, existing shareholders only, or the company itself where a buyback is possible | Two to four named buyers, existing investors invited first |
| Excluded buyers | Competitors, sanctioned or unwanted holders, by name or by type | Competitor list kept by the company |
| Maximum per buyer | Percentage of share capital after the window | Below any threshold that gives minority rights the company cares about |
| Price | Reference price, floor and ceiling. One clearing price for all sellers | Reference from last round or valuation report, floor and ceiling set by the board |
| Right of first refusal | Waive for the window, run it inside the window, or assign it to the approved buyers | Collect waivers up front |
| Rights of the new holders | Adherence to the shareholders' agreement, voting through proxy or nominee, information rights, lock-up | Adherence required, one nominee line on the register if the company wants it |
| Information | What goes in the DD pack, who sees it, for how long | Standard pack, buyers under NDA only |
| Timing | Opening and closing dates, blackout periods around funding rounds | One or two windows a year |
| Stop button | Board can cancel the window any time before signing | Always on |

## Buyer onboarding and KYC

A buyer onboards once and can then be invited to windows by any client. Onboarding collects:

- Legal entity details, ownership and control structure, and beneficial owners
- KYC and AML checks, sanctions and PEP screening, refreshed on a schedule and before each settlement
- Investor classification. Only professional investors and eligible counterparties in the first version
- Source of funds and proof of funds for the amount they want to commit
- Investment criteria: stage, sector, geography, ticket size, minimum holding, need for information or governance rights
- Standing terms: platform NDA, acceptance of the standard transfer agreement and the conduct rules (no approach to employees outside a window, no use of information for other purposes)

The pool is the asset that makes this work, so it needs a few rules. A buyer who is approved in the pool isn't approved for a company. The company always chooses who is invited, and can see the buyer's profile, their other holdings in the pool where the buyer agrees to share it, and whether they have completed past windows as committed. Buyers who give indications and repeatedly don't follow through lose their place.

KYC is run through a provider we integrate with. If OFS is the regulated party for a window, onboarding has to meet OFS's client onboarding standard, so we should build it to that standard from the start.

## Data room and DD pack

The pack is short and the same for every company, so buyers learn to read it quickly and companies know what they are signing up to before they start. The UK PISCES core disclosure list is a sensible model, and I have trimmed it for companies of our clients' size.

| Section | Content | Source |
|---|---|---|
| Company overview | What the company does, markets, organisation, key people | Company fills in a template |
| Financials | Annual accounts for the last two or three years, latest management accounts, cash position, debt | Upload |
| Trading update | Short statement from management on current trading and outlook, with a clear caveat | Company |
| Capital structure | Share classes, fully diluted cap table, option pool, convertibles, liquidation preferences | Generated from Optio |
| Shareholders | Holders above a threshold, board composition | Generated from Optio |
| Rights attached to the shares | Summary of articles and shareholders' agreement: transfer rules, drag and tag, preferences, leaver terms | Company's lawyer, once, then reused |
| Transaction history | Past rounds and past windows with prices | Generated from Optio |
| Material matters | Significant contracts, litigation, regulatory matters, related-party dealings | Company |
| Directors' and insiders' dealings | Whether directors or senior managers are selling in this window | Generated from elections |
| Valuation reference | The report or round used for the reference price | Valuation partner or company |

Sellers get an information notice with the same facts in shorter form, so that buyers and sellers trade on the same information. The data room logs access, applies watermarks, closes when the window closes and keeps a frozen copy of what was shown, since that is the record if anyone later disputes what they were told.

## Pricing input

Optio doesn't set the price. The module collects the inputs and shows them to the board in a standard way:

1. A reference price. Either the price in the last priced round (with its date and share class), a valuation report from a partner, or the price in the last window.
2. An adjustment for share class and time. Ordinary shares normally price below preferred shares, and a round that is 18 months old says less than one that is three months old. The system shows the reference with these facts next to it and doesn't calculate a "fair" price.
3. A band. The board sets a floor and a ceiling around the reference. As a guide from US data, company-run tenders within about a year of the last round have cleared at a median of 0% discount, with most between 0% and 15%. A round older than two years, or from before 2023, is no longer a usable anchor.
4. Buyer indications from the soft-sounding step, which tell the board whether the band is realistic before sellers are told anything.
5. One clearing price for the window, approved by the board, that all sellers receive.

The first version supports a fixed-price window (one buyer or a small group at one agreed price). A sealed-bid version, where several buyers bid inside the band and the board picks the clearing price, comes later and needs a regulatory check first.

## Tax and payroll by country

The module calculates and reports, but the rules differ enough that each country needs its own set-up, confirmed by a tax adviser before the first window.

| Country | What the module has to handle |
|---|---|
| Norway | Gains on shares taxed at an effective 37.84%. Ordinary options taxed as salary at exercise, with employer's social security, so an exercise-and-sell window runs through payroll (a-melding). Options under the start-up scheme are taxed only at sale, but can only be exercised three to ten years after grant, so eligibility has to check grant dates. Annual shareholder register return (RF-1086). |
| UK | EMI holders keep income tax relief only if the window is a valid exercise event in their option terms. A planned window can make shares readily convertible assets, which pulls unapproved option gains into PAYE and NIC. Stamp duty at 0.5% on the transfer outside PISCES. ERS annual return by 6 July. |
| Germany | Most employees hold virtual options. A payout is salary, paid by the company, so a third-party sale only works where real shares exist. Not in the first version. |

## Documents and signing

All documents are generated from the window settings and the register, so names, holdings and amounts aren't typed twice. The set is:

- Board resolution opening the window and, later, approving the transfers
- Window terms and information notice to sellers
- NDA for buyers
- Standard share transfer agreement with limited seller warranties (title and capacity) and no business warranties from employees
- Option exercise notice linked to the sale, with exercise price netted from proceeds
- Right of first refusal notice and waiver
- Adherence to the shareholders' agreement for buyers
- Country-specific transfer formalities, for example the notice of acquisition to the company in Norway and the stock transfer form in the UK
- Settlement instruction and closing confirmation
- Transaction statement for each seller, with the figures needed for their tax return

Templates are per country and reviewed by a law firm partner. The company's own lawyer can change them, but the selling point is that they rarely need to. E-signing uses a provider that supports BankID in the Nordics and qualified signatures where needed. German GmbH shares need a notary for transfers, so the first version doesn't support them.

## Settlement and register

Settlement is delivery against payment in a simple form. The register is only updated when the money is confirmed in the escrow or client account, and money is only released when the transfers are approved and signed. Holding client money is a regulated activity, so this step runs through OFS or a bank or law firm escrow, never through Optio's own accounts.

Because we hold the register, the update is one posting that changes the register, the cap table and the plan records together. This is where we should be clearly better than a venue, which has to instruct a registrar and wait.

## What we build and what partners bring

| Area | Optio builds | Partners bring |
|---|---|---|
| Process | Window workflow, eligibility, elections, allocation, approvals | |
| Register and cap table | Transfer posting, option exercise, audit trail | |
| Buyers | Pool, onboarding workflow, profiles, invitations | The buyers themselves and their capital |
| KYC | Workflow and record keeping | KYC and screening provider |
| Price | Collecting and presenting inputs | Valuation reports, buyer price views |
| DD pack | Template, data room, auto-generated sections | Company content, legal summary of share rights |
| Documents | Generation, signing flow, storage | Legal templates per country, e-signing provider |
| Money | Instructions, reconciliation, release approvals | Escrow or client money account (OFS, bank or law firm) |
| Regulated steps | Technology and operations | The licence: OFS or an external investment firm |
| Tax | Calculations, statements, payroll and tax files | Tax opinions per country |

## First version and later

| | First version | Later |
|---|---|---|
| Markets | Norway and the UK, then Sweden and Denmark | Germany (AG and SE first), rest of Europe |
| Window type | Fixed price, one to four named buyers | Sealed-bid inside a band, recurring programmes |
| Buyers | Professional investors invited by the company | Wider pool, existing shareholders buying, company buybacks |
| Sellers | Shares and vested options, employees and named investors | Leavers' programmes, founders with board-set limits |
| DD pack | Standard template with generated cap table sections | Pack kept alive between windows, light quarterly update |
| Price | Reference plus board-set band | Price history across windows, partner valuations in the flow |
| Money | Escrow through one partner | OFS client money, multi-currency, payroll netting |
| Register | Direct holdings | Nominee or pooled vehicle so buyers are one line |
| Regulation | Company-run offer, Optio as administrator | OFS as arranger, link to PISCES operators and any EU equivalent |

## How we know it works

- Number of clients that open a window, and how many run a second one
- Share of eligible sellers who take part, and share of offered amount that is bought
- Time from board decision to updated register
- Number of active buyers in the pool, and how many windows each has completed
- Hours of manual work per window for our team and for the company

## Open questions

- Legal structure of the first window. I want written advice on whether a company-run, fixed-price window with named buyers keeps Optio outside the licence requirement in Norway and the UK, and where OFS has to step in.
- OFS scope. Does the licence cover the services we would need for unlisted shares, and in which countries?
- Fees. A fee per window paid by the company is simple. A percentage of the amount traded pays better but looks more like brokerage, so it probably has to sit in OFS.
- Tax on sales above market value. If a buyer pays more than the tax value, some countries treat part of the gain as salary. We need a clear rule per country before the first window.
- Financing of exercise. Sellers who exercise options to sell need the exercise price and tax covered at settlement. Netting from proceeds solves it if the payment flow allows it.
- Information and liability. Who is responsible if the DD pack is wrong? The company owns the content, and our terms need to say so.
- Small tickets. Funds have minimum sizes. Do we need to bundle sellers into one transaction per buyer, and is a nominee structure needed from the start?
- What we have today. This spec assumes the register and cap table in Optio are complete enough to be the source for transfers. Product should confirm where that holds and where it doesn't.
