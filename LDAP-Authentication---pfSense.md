<p id="bkmrk-system--%3E-user-manag"><strong>System -&gt; User Manager -&gt; Authentication Servers -&gt; Add</strong></p>
<pre><code class="language-">Descriptive name: &lt;your ldap name&gt;
Hostname or IP address: &lt;your ldap ip&gt;
Transport: TCP
Peer Certificate Authority: Do not change/use
Protocol version: 3
Server Timeout 25
Search Scope: Entire Tree
Base DN: dc=example,dc=com
Authenication containers: ou=Users,dc=example,dc=com
Extended query: unchecked/No
Bind anonymous: unchecked/No
Bind credentials: cn=admin,dc=example,dc=com - &lt;ldap password&gt;
Intial Template: OpenLDAP
User naming attribute: cn
Group naming attribute: cn
Group member attribute: memberOf
RFC 2307 Groups: unchecked/No
Group Object Class: groupOfNames
UTF8 Enconde: checked/Yes
Username Alterations: unchecked/No</code></pre>
<p id="bkmrk-system--%3E-user-manag-0"><strong>System -&gt; User Manager -&gt; Groups -&gt; Add</strong></p>
<pre><code class="language-">Group name: &lt;your group name from ldap&gt;
Scope: remote
Description: Administrators from LDAP
Group membership: Do not change</code></pre>
<p id="bkmrk-edit-the-group-you-j">Edit the Group you just created,&nbsp; <strong>Assigned Privileges -&gt; Add</strong></p>
<p id="bkmrk-assign-webcfg---all-"><span class="help-block">Assign <strong>WebCfg - All pages</strong></span> would make this group admin already, then please assign "User - *"&nbsp; according to your need. I would create a superadmin group first then create groups with less privileges&nbsp;</p>
<p id="bkmrk-system--%3E-user-manag-1"><strong>System -&gt; User Manager -&gt; Settings</strong></p>
<p id="bkmrk-change-authenticatio">Change Authentication Server to <strong>&lt;your ldap name&gt;</strong></p>
<p id="bkmrk-click-saves-%26-test-a">click <strong>Saves &amp; Test </strong>and make sure all with green check passed</p>
<p id="bkmrk-for-more-trouble-sho">For more trouble shooting can go to <strong>Diagnostics - Authentication&nbsp;<br /></strong></p>
<p id="bkmrk-vpn%C2%A0--%3E-openvpn%C2%A0--"><strong>VPN&nbsp; -&gt; OpenVPN&nbsp; -&gt; Servers -&gt; Add </strong>and create an openvpn server to your specifics<br />Then edit it and for <strong>Backend for authentication</strong> , select <strong>&lt;your ldap name&gt;</strong><br />It is suggested that create a different group with different privileges for openvpn users, they do not need admin rights.</p>