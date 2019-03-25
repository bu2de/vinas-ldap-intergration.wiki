<p id="bkmrk-login-into-openmedia">Login into openmediavault, go to <strong>System -&gt; Plugins</strong> and install <strong>openmediavault-ldap</strong> 4.0.6-1 or newer</p>
<p id="bkmrk-go-to-access-rights-">Go to <strong>Access Rights Management -&gt; Directory Service</strong></p>
<pre><code class="language-">Enable: Yes
Host: &lt;ldap server ip&gt;
Port: 389
Enable SSL/TLS: No
Base DN : dc=example,dc=com
Root Bind DN: cn=admin,dc=example,dc=com
Password: &lt;ldap password&gt;
Users suffix: ou=Uers
Group suffix: ou=Groups
Enable PAM: Yes</code></pre>
<p id="bkmrk-you-should-be-able-t">You should be able to see User and Group populate from LDAP</p>