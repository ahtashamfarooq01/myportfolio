---
status: published
language: en
author: Ahtasham Farooq
meta_title: "Website Redesign or Rebuild? A Small Business Guide"
meta_description: "Follow a sample customer journey to decide whether your website needs a small fix, a redesign or a rebuild. Includes a worked example and questions for your developer."
planned_slug: /insights/website-redesign-or-rebuild/
---

# Website Redesign or Rebuild? How to Decide What Your Business Needs

Suppose you run a plumbing business. Customers keep calling to ask whether you cover their postcode, even though your website has a service-area page. One developer offers a new homepage. Another proposes moving the whole site. Before you compare their prices, open the site on your phone and try to answer the customer's question.

Can you reach the list from the page for boiler repairs? Can you read it without zooming? Can the person who answers the phone update it when your coverage changes? Each answer points to a different piece of work. Only the last question tells you much about the system underneath.

A small fix can put missing information in reach. A redesign changes how visitors move through the site while keeping the tools your team uses. A rebuild replaces part or all of the software behind those tools. The quickest way to choose is to watch what happens on both sides of a single enquiry.

## Start with the job a customer came to do

Choose one task that matters to the business. For a plumbing company, that might be “check coverage and request a boiler repair.” Start on the service page, since someone searching for a repair may never see your homepage. Follow the journey all the way through. Submit an agreed test enquiry, check which inbox receives it and see whether the customer gets a clear confirmation. Use the [W3C accessibility checklist](https://www.w3.org/WAI/test-evaluate/preliminary/) to check whether visitors can read the form labels and move between fields with a keyboard.

Write down the first step that fails. “The website feels dated” gives a developer little to investigate. “On a phone, the coverage link sits below the enquiry form, so customers enter their details before they discover we cannot serve them” gives you a change you can try and a result you can check.

## Match the size of the change to the problem

| What you find | A sensible first step | How to check it worked |
|---|---|---|
| Coverage information is accurate but hard to find on one busy page. | Put a short coverage summary beside the enquiry button. | Ask someone unfamiliar with the business to check their postcode before contacting you. |
| Customers struggle across several pages, while staff can edit content and enquiries arrive reliably. | Redesign the shared service-page template and navigation. Pilot it on one service first. | Test the same journey on a phone and check that staff can publish the revised pages themselves. |
| Each page has its own hard-coded coverage list and different forms send requests to different teams. | Have a developer test one shared coverage record and one routing rule in the existing system. | Change a postcode once and submit test requests for two areas. Check the pages and both inboxes. |

That third case deserves investigation before anyone prices a full rebuild. If one shared component solves it, you can keep the rest of the site. If the existing system cannot support a business-critical rule, ask the developer to show where the test failed and which parts actually need replacing.

## Work through two versions of the same plumbing website

In the first version, the office manager already maintains a single coverage list. The service pages load it correctly, but the link is labelled “More information” and disappears into the mobile footer. Moving it beside the booking button and renaming it “Check areas we cover” is a useful first experiment. Watch a new visitor use the page before commissioning ten new layouts.

In the second version, the business has opened another branch. The same postcode now goes to different teams depending on the service. Staff copy enquiries between inboxes, and correcting an area on one page leaves the old information on five others. A new layout would still leave that work with the receptionist. Ask for a small working prototype that takes a service and postcode, displays the coverage decision and delivers the enquiry to the right branch. Once that works, you can price extending it to every service. A rebuild becomes easier to justify if replacing the underlying system costs less to run and maintain than adapting it to those rules.

## Compare quotes against one acceptance test

Give each developer the same example: “A customer on a phone enters a covered postcode, requests a boiler repair and gets confirmation. The correct branch receives the enquiry. Tomorrow, our office manager can change coverage without calling a developer.” Add one uncovered postcode so the team also demonstrates what happens when a booking should stop.

Ask each supplier to identify the pages, content and integrations they will keep, what they will replace, and who will maintain the result. Get content migration, redirects, form testing and post-launch fixes itemised where they apply. The [small business website cost guide](/insights/website-cost/) has a worksheet for comparing those costs. If a proposal also changes your platform, use the [WordPress and custom website comparison](/insights/wordpress-vs-custom-website/) to weigh the editing and maintenance implications.

## Protect what already brings in work

Before either project starts, list the service pages customers already land on, the phone numbers they call and the forms that produce genuine enquiries. Record a baseline you can revisit, such as how many callers in a typical week ask about coverage. If a page address changes, map its old address to the closest relevant new page and test the redirect. For a page-by-page migration plan, follow the [Google Search Central guide to changing URLs](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes). After launch, repeat the original phone test and confirm delivery with the receptionist. A success message on the screen only proves that the customer saw a success message.

For the plumbing business, the decision comes down to two observations: can a customer find the right answer, and can staff keep that answer accurate? Start with the smallest change that solves both. If you're [discussing the project with a developer](/index.html#contact), bring the troublesome page, one customer task and one example of what your team has to fix by hand. Those three things make a better brief than “we need a new website.”
