# Frequently Asked Questions (FAQ)

> [!IMPORTANT]
> This document covers common questions about the **Design Tokens Export & Deploy** plugin (Figma & Penpot), from installation to troubleshooting.

---

## 🚀 Getting started

<details>

<summary>How do I install the plugin?</summary>

<br />

Choose your platform:

- **Figma**: Go to the [plugin page on Figma Community](https://www.figma.com/community/plugin/1474166340745390696) and click "Open in...". Then open a Figma file, go to Plugins > Figma CSS Variables: Design Tokens Export & Deploy. See [Use plugins in files from Figma](https://help.figma.com/hc/en-us/articles/360042532714-Use-plugins-in-files).
- **Penpot**: Go to the plugin page on [Penpot Plugin Hub](https://penpot.app/penpothub/plugins/design-tokens-export-and-deploy) and click **Install**. The plugin will appear in your Plugin Manager (`Ctrl + Alt + P`). See [Penpot plugins guide](https://help.penpot.app/plugins/getting-started/).

</details>

<details>

<summary>The plugin won't launch, what should I do?</summary>

<br />

Ensure your design tool is up to date and that the plugin is properly installed. Check your internet connection and look for any errors displayed in the tool. Additionally, try restarting both the tool and the plugin.

Check the browser's Developer Tools (right-click > Inspect > Console tab). If there are errors, share them on the [GitHub Discussions](https://github.com/figma-css-variables/community/discussions) with a reproduction scenario and captures of the error messages.

</details>

## 💳 Subscription

<details>

<summary>How do I subscribe?</summary>

<br />

Click the **✦ Pro** badge in the navigation, or any upgrade button in the plugin (Export, Check or Deploy tab). Pick **Monthly (€5)** or **Yearly (€50, 2 months free)**, then complete the payment on Stripe Checkout. After a successful payment, your access is updated automatically. The price is the same on Figma and Penpot.

</details>

<details>

<summary>How do I manage or cancel my subscription?</summary>

<br />

Go to the **Settings** tab and click **Manage billing**. Stripe's customer portal opens in your browser: enter the e-mail address used at checkout, and Stripe sends you a sign-in link. There you can update your payment method, view invoices, switch between monthly and yearly, or cancel. A cancellation takes effect at the end of the period you already paid for.

</details>

<details>

<summary>What happens if my payment fails?</summary>

<br />

Stripe e-mails you and retries the payment automatically for about two weeks, and Pro stays active meanwhile. If every retry fails, the subscription is canceled and Pro features are locked. You can update your payment method at any time from **Settings > Manage billing**.

</details>

<details>

<summary>What features are included in the subscription?</summary>

<br />

See the [Free and Pro table](README.md#free-and-pro) or the Pro section of the [Figma](https://www.figma.com/community/plugin/1474166340745390696) and [Penpot](https://penpot.app/penpothub/plugins/design-tokens-export-and-deploy) store pages.

Free includes 3 exports per month (the counter resets 30 days after your first export), the Check tab with issue counts, and one free Git push. Pro removes the limits.

</details>

<details>

<summary>How much does Pro cost?</summary>

<br />

€5/month, or €50/year (2 months free), on both Figma and Penpot. Prices are shown in euros; taxes may apply depending on your country.

</details>

<details>

<summary>Is my subscription tied to a specific platform account?</summary>

<br />

Yes. Your subscription is linked to the **account** you used when subscribing (your Figma or Penpot account depending on the platform you subscribed from). Make sure you're logged into the same account when using the plugin. If you use multiple accounts, you'll need a subscription for each one.

</details>

## 🔑 Existing license holders

<details>

<summary>I had a license before. What do I need to do?</summary>

<br />

Nothing. Your license was automatically linked to your account. If your Pro status doesn't show as active, click the **Sync** button (circular arrows icon) in the plugin's navigation bar to force a status check.

</details>

## ⚙️ Usage

<details>

<summary>How do I export my tokens?</summary>

<br />

Go to the **Export** tab, select a collection and mode, preview the output, then click **Copy**, or **Download all** to get every selected collection and mode at once. Free includes 3 exports per month. Each Copy or Download all uses one export. The counter resets 30 days after your first export.

**Pro users**: unlimited exports.

</details>

<details>

<summary>Some design tokens aren't exporting properly. What's happening?</summary>

<br />

The plugin applies transformations to ensure valid output for each target language:

- Slashes (`/`) and spaces are replaced with hyphens (`-`) in names
- Numeric values (FLOAT type) automatically append the `px` unit
- Design tokens are sorted alphabetically
- Colors with an opacity are exported with their final color

</details>

<details>

<summary>Why is a variable missing from my export?</summary>

<br />

Open the **Check** tab: it lists what is left out and why. The usual causes:

- The variable points to a team library variable that the plugin could not read
- Its value can't be exported (for example an animation variable on Figma, or a length in `rem` or in `%` on Penpot)
- Two variables end up with the same exported name
- On Penpot, its token set is not active

Text, color and effect **styles** are not exported, only variables.

</details>

<details>

<summary>Are team library variables exported? (Figma)</summary>

<br />

Yes. A variable that points to a library variable is exported with the library's value, not as a reference, because the library is not part of your export. The plugin can't tell which library mode matches yours, so it uses the library's default mode. The Check tells you which one it used. To get another value, give the variable its own value.

</details>

<details>

<summary>Can I export multiple collections at once?</summary>

<br />

Yes. **Download all** gives you every selected collection and mode in one ZIP file, and uses one export. **Copy** only takes one mode of a collection at a time, so use **Download all** for several. **Deploy** also lets you choose the collections and modes to push in one commit (one free push, then Pro).

</details>

## 🌐 Git Deployment (1 free push, then Pro)

<details>

<summary>How do I enable Git deployment?</summary>

<br />

Go to the **Settings** tab and add a Git provider (**Create a token** opens the provider's token page with the right permissions where possible). Then go to the **Deploy** tab, select your provider, choose the collection modes to export, and click **Publish**. Your first push is free (one time per installation, it never resets); unlimited pushes need Pro. A failed push does not use the free one.

If the subscription status doesn't update immediately after you subscribe, click the **Sync** button (circular arrows icon) in the plugin's navigation bar.

</details>

<details>

<summary>I can't add a Git provider. What should I check?</summary>

<br />

Ensure your personal access token is valid and has the necessary permissions and the user/organization name, repository and branch are correct. For self-hosted GitLab, include the host URL (e.g., `mycustomgitlab.com`).

Check resources:

- [GitHub Personal Access Token documentation](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-token)
- [GitLab Personal Access Token documentation](https://docs.gitlab.com/user/profile/personal_access_tokens)

</details>

<details>

<summary>My push to Git fails. How can I fix it?</summary>

<br />

Troubleshoot with these steps:

- Check that the token has sufficient write permissions
- Verify the branch exists (the plugin will create it automatically if permissions allow)
- Ensure the repository URL and provider details are correct
- Confirm that the selected collections and modes are not empty

</details>

<details>

<summary>Can I push to specific branches?</summary>

<br />

Yes, you can specify the target branch in the provider settings. If the branch doesn't exist, the plugin will create it automatically.

</details>

<details>

<summary>Can I push to specific directories?</summary>

<br />

Yes, you can specify the base path in the provider settings. If the directories don't exist, the plugin will create them automatically.

</details>

## 🔐 Security

<details>

<summary>Where are my Git provider details stored?</summary>

<br />

All Git provider data (token, owner, repository, etc.) is stored **locally** on your machine to ensure your privacy and security.

</details>

<details>

<summary>What data does the plugin send to your servers?</summary>

<br />

When checking subscription status, the plugin sends your **user ID** to verify your access. No email or personal information is sent. Usage analytics use a separate random identifier, not linked to your account. See [Privacy](PRIVACY.md).

</details>

## Troubleshooting

<details>

<summary>I subscribed but the plugin still shows Inactive. What should I do?</summary>

<br />

First, make sure you're logged into the same **account** used for the subscription. Then click the **Sync** button (circular arrows icon) in the plugin's navigation bar to force a status check. If it still shows Inactive, try closing and reopening the plugin.

Activation is automatic and usually takes a few seconds. The Sync button simply speeds up the process.

</details>

<details>

<summary>The deployment fails every time. What can I check?</summary>

<br />

Make sure:

- The token has the necessary permissions
- The target branch exists or that your token allows branch creation
- The selected collections and modes aren't empty

</details>

## 📬 Contact & Support

<details>

<summary>How do I report a bug or request a feature?</summary>

<br />

Use the [GitHub Issues](https://github.com/figma-css-variables/community/issues) page for bug reports or feature requests. For general questions, join the [GitHub Discussions](https://github.com/figma-css-variables/community/discussions).

</details>

<details>

<summary>How can I get support?</summary>

<br />

If your question isn't covered here, please post in our [GitHub Discussions](https://github.com/figma-css-variables/community/discussions), and we'll help as soon as possible.

</details>
