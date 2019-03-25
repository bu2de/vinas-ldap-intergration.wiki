<p id="bkmrk-ssh-into-bookstack-i">ssh into bookstack instance and edit <strong>/var/www/BookStack/.env</strong> , add following config</p>
<pre><code class="language-">AUTH_METHOD=ldap
LDAP_SERVER=ldap://&lt;your ldap ip&gt;:389
LDAP_BASE_DN=dc=example,dc=com
LDAP_DN=cn=admin,dc=example,dc=com
LDAP_PASS=&lt;ldap password&gt;
LDAP_USER_FILTER=(&amp;(objectClass=inetOrgPerson)(cn=${user}))
LDAP_VERSION=3
LDAP_EMAIL_ATTRIBUTE=mail
LDAP_DISPLAY_NAME_ATTRIBUTE=gecos

LDAP_USER_TO_GROUPS=true
LDAP_GROUP_ATTRIBUTE="memberOf"
LDAP_REMOVE_FROM_GROUPS=false

APP_DEBUG=false</code></pre>
<p id="bkmrk-login-to-bookstack-s">Login to Bookstack site and go to <strong>Settings -&gt; Roles -&gt; Create New Role</strong></p>
<pre><code class="language-">Role Name: &lt;best to match ldap group name&gt;
Short Description of Role: Administrator from LDAP
External Authenication IDs: &lt;ldap group name&gt;  Not Full DN, just "administrators" or "bookstackadmin"
System Permissions: All Checked
Asset Permissions: All Checked</code></pre>
<p id="bkmrk-this-will-create-a-s">This will create a super admin role.</p>