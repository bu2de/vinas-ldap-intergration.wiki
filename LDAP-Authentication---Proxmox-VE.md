<p id="bkmrk-datacenter--%3E-permis"><strong>Datacenter -&gt; Permission -&gt; Authentication -&gt; Add -&gt; LDAP Server<br /></strong></p>
<pre><code class="language-">Realm:&nbsp; &lt;your ldap name&gt;
Base Domain Name: ou=Users,dc=example,dc=com
User Attribute Name: cn
Default: unchecked/No
Server: &lt;ldap server ip&gt;
Fallback Server: &lt;ldap slave serverip if you have one&gt;
Port: 389
SSL: unchecked/No
TFA: None
Comment: LDAP authenication server</code></pre>
<p id="bkmrk-datacenter--%3E-permis-0"><strong>Datacenter -&gt; Permission -&gt; Users-&gt; Add <br /></strong></p>
<pre><code class="language-">Username: &lt;cn of a ldap user like test.user&gt;
Realm: LDAP authenication server
Group: admin (you need to previously create one first and assign Roles to Group via CLI)
Expire: Never
Enabled: checked/Yes
First Name: &lt;ldap givenName&gt;
Last Name: &lt;ldap sn&gt;
Email: &lt;ldap mail&gt;
Comment: &lt;blank&gt;
Keys IDs: &lt;blank&gt;</code></pre>
<p id="bkmrk-please-note-that-pve">Please note that PVE does not automatically populate user/group information like other packages.&nbsp; It uses ldap server primarily only for password authentication only. Also, LDAP Realm Users cannot access server console via web interface</p>