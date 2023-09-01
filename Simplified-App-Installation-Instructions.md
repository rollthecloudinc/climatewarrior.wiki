Here's a simplified version of your instruction manual for using the Climate Warrior GitHub app:
Initiate Transactional Emails: We use AWS SES for transactional emails. Since our account is in sandbox mode, please email [hi@rollthecloud.com](mailto:hi@rollthecloud.com) with your GitHub primary email address before starting the process. We'll notify you once your email address is ready for transactional emails.
Create New Repository: Visit [this link](https://github.com/rollthecloudinc/spearhead-objects-prod) to create a new repository using the provided template.
Install Climate Warrior GitHub App: Next, visit the [Climate Warrior GitHub App installation page](https://vertigo.druidcloud.app/) and click 'Install App'. You will be redirected to GitHub to complete the installation.
Complete Installation: After successful installation, you will be provided with user info and a new user ID.

Check Your Email: You will receive an email from [sso@druidcloud.io](mailto:sso@druidcloud.io) titled "Greetings, Username". This email will contain a temporary password.
Visit the URL: Copy the temporary password and visit [this URL](https://vertigo.druidcloud.app/pages/create-panel-page). Click the menu icon in the top left corner to reveal a login button.
Login to Climate Warrior App: Click the login button and enter your GitHub username and the temporary password.

Reset Password: After logging in, you'll be prompted to reset your password. Follow the instructions and check your email for a verification code. Use this code to reset your password.
Install GitHub App: Now, visit [Climate Warrior app GitHub App page](https://github.com/apps/climate-warrior-official) and click 'Install'. The app needs to be configured to write to either all repos or specific repos under your account.

Test HEDGE: To test HEDGE, we recommend downloading [Insomnia](https://insomnia.rest/).

Obtain id_token: Login again to obtain an id_token. You can copy this from the browser dev tools.
Create a New POST Request: Once Insomnia is installed, create a new POST request using the id_token. Replace {user} and {repo} in the URL with your GitHub username and repo that you granted the Climate Warrior GitHub app access to.
Set Up the Repo as a GitHub Pages Website: Finally, set up the repo as a GitHub Pages website. Visit the repository settings and under 'Branch', select 'master' and click 'Save'.
Verify the Website: After a minute, refresh the page. There should be a banner at the top with the new GitHub pages website. Verify that the website serves the test JSON properly.
Complete Integration: Your GitHub account is now fully integrated with the Climate Warrior App. You can use the HEDGE API to write to any repo that the GitHub App is granted permission through the Climate Warrior App Configuration settings located under Integration / Applications inside your GitHub account's settings page.