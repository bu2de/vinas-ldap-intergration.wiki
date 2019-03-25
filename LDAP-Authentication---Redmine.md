<p id="bkmrk-login-into-redmine-w">Login into redmine website and <strong>Administration -&gt; LDAP authenication -&gt; New authenication mode</strong></p>
<pre><code class="language-">Name: &lt;your ldap server name&gt;
Host: &lt;ldap server ip&gt;
Port: 389 LDAP
Account: cn=admin,dc=example,dc=com
Password: &lt;your ldap password&gt;
Base DN: ou=Users,dc=poc2018,dc=com
LDAP filter: (&amp;(objectClass=posixAccount)(memberOf=cn=redmine,ou=Groups,dc=example,dc=com))
Timeout: 25
On-the-fly user creation: checked/Yes

Attributes
Login attribute: cn
Firstname attribute: givenName
Lastname attribute: sn
Email attribute: mail</code></pre>

<p id="bkmrk-must-support-membero">Must support memberOf, otherwise all your ldap user can login into your redmine. You may find other ways to limit your users by using other attributes but its not indexed and its harder to manage as the fields is buried in each user.</p>
<p id="bkmrk-go-to-administration">Go to <strong>Administration -&gt; Users -&gt; New user</strong></p>
<ol id="bkmrk-change-authenication">
<li>Change <strong>Authenication mode</strong> to the &lt;ldap server name&gt;</li>
<li>click on Login and begin to type user's cn, it has fuzzy search so you can select from result</li>
<li>All necessary fields will autocomplete and you can modify other attributes.&nbsp; Please note do not grant to many Administrators in redmine.</li>
</ol>