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

## What the connector can change

Besides reading data, the connector's tools can make these changes in your involve.me account, within your permissions:

- **Publish:** publish, close, reopen or archive a funnel. A published funnel is public at its link.
- **Send:** invite a person to your organization, which sends them an invitation email. A response export emails you when the file is ready. Creating or updating a contact can start email workflows, contact sync or notifications you've set up.
- **Delete:** delete funnels, workspaces (with their funnels and uploaded files), selected responses (with linked personal data, uploads and signatures), CRM contacts, contact comments, and CRM properties, tags and segments. Deleting a contact is permanent and also anonymizes or deletes funnel data matched by its email, whichever you choose.
- **Change access:** invite team members, change a member's role or workspace access, remove members, and change organization settings (owners only). Removing a member's last workspace can also end their organization membership.
- **Change data:** create and update contacts, CRM properties, tags, segments and funnel-to-CRM mappings, opt contacts out of email (this can't be undone through the connector), and sync past submissions to the CRM, which can overwrite existing values. Create organizations, workspaces and funnel drafts, and change funnel settings.
- **Payments:** none. Billing is read-only, so the connector can't pay, change your plan or start a payment.

The connector tells Claude to ask you before it publishes, deletes, changes someone's access or sends an invitation.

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
