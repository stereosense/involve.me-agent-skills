# involve.me

Save leads from your own website, app or forms to the involve.me CRM, and work with your contacts and funnels from Claude.

involve.me is the lead capture, CRM and email workflow automation platform. Contacts you send through the headless CRM API are stored in the CRM with their fields, custom properties and tags, and the CRM has no limit on stored contacts.

## What's included

- **headless-crm-api skill.** Claude loads it when you want to save leads from a form, quiz or calculator on your own site or app to the involve.me CRM, or fix that integration. It reads your CRM properties and tags, writes the backend code for your stack, maps your form fields to contact fields, handles duplicates by email and checks that the first contact arrived.
- **involve.me connector** at `https://app.involve.me/mcp`, the same server as the involve.me connector in the Claude directory. Use it to find, add and update CRM contacts, set up properties, tags and segments, create funnel drafts from templates, publish or close funnels, analyze and export responses, and read billing details.

## What it runs and sends

- The plugin has no scripts or hooks. The skill is instructions for Claude.
- The plugin talks to one service: involve.me, at `app.involve.me`.
- The connector signs you in to involve.me with OAuth. Claude acts with your involve.me permissions and only reaches organizations your account can access.
- The backend code the skill helps you write runs on your server. For each form submission it sends the contact's email, plus the fields, custom properties and tags you choose, to `https://app.involve.me/api/v1/organizations/{organization_id}/contacts` with an organization API token.
- That endpoint only adds or updates contacts, matched by email. It cannot read, list or delete them, and it accepts 60 requests a minute.
- An owner or admin creates the token in the involve.me organization settings, sets when it expires and can revoke it there. Store it in your backend secrets only, never in chat, frontend code or this plugin.
- Adding or updating a contact can trigger email workflows, contact sync or notifications you've set up in involve.me. The skill's test submission creates a real contact, so use a test address.

## Get started

1. Add the plugin, then connect the involve.me connector on the plugin's page and sign in. On Team and Enterprise plans, an Owner adds the connector for the organization first.
2. Try a prompt:
   - "Help me connect the form on my website to the involve.me CRM, including field mapping and duplicate handling."
   - "Help me add a new CRM contact and set their pipeline stage, tags and assigned teammate."
   - "Create a solar quote calculator from a template that qualifies homeowners."

## Requirements

An involve.me account. Contact tools and API tokens need an owner or admin of the organization. Permissions and plan limits apply. involve.me is SOC 2 Type II audited and GDPR-compliant.

## Support

- Help: https://help.involve.me/en/articles/18310900-connect-involve-me-to-claude-and-chatgpt-or-any-mcp-ready-assistant
- Privacy: https://www.involve.me/privacy
- Terms: https://www.involve.me/terms
