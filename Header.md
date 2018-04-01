# components/HeaderComponent.js

<p>The header component will appear at the top of all pages.</p>

The header will contain references (displayed as links) to a LoginComponent denoted as <code>\<LoginComponent/\></code>, a RegistrationComponent denoted as <code>\<RegistrationComponent/\></code> and a LogoutComponent denoted as <code>\<LogoutComponent/\></code>.

**NOTE:**  Other valid information may be added, so this is a bare minimum representation of the header.

## Usage
**<code>\<LoginComponent/\></code>**
<p>When the link is clicked, the user is redirected to the login page.  Once their credentials are verified, the user is redirected to their Home page.</p>

**<code>\<RegistrationComponent/\></code>**
<p>When the link is clicked, the user is redirected to the registration page. After the form is validated and no users currently hold the chosen username, the user is directed to their home page.</p>

**<code>\<LogoutComponent/\></code>**
<p>If the user is logged in, then the login and registration components are replaced with the logout link in its place. 
 On the left side of the header, the username will be displayed.</p>

### **Please review the Login and Registration Component documentation for their exact use.** 