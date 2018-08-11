<div id="featured-content" class="grid col-460">
<div class="post-entry">
<h2>Quick Start &ndash; Setting Up / Install</h2>
<p>Install:</p>
<p><code>chmod +x wordshell<br />mv wordshell /usr/local/sbin<br />wordshell --checkrequirements</code></p>
<p>Start using, by adding a new site:</p>
<p><code>wordshell --addsite</code></p>
<p><a name="sitemanage"></a></p>
<h2>Site management</h2>
<p>These commands manage&nbsp;<strong>WordShell&rsquo;s</strong>&nbsp;list of sites to work with (they do not do anything to the WordPress site itself.</p>
<p><code>wordshell --addsite</code><br /><code>wordshell mysite --delsite<br /></code><code>wordshell mysite --disablesite</code><br /><code>wordshell mysite --enablesite</code><br /><code>wordshell --listsites</code><br /><code>wordshell --listsites --showpass</code></p>
<h2>List plugins/themes/core and updates</h2>
<p><code>wordshell mysite --list</code></p>
<p><code>wordshell mysite --listupdates</code><code></code></p>
<p><code>wordshell mysite --listonlythirdparty</code></p>
<p><code>wordshell mysite --list --everything</code></p>
<p>In the above, you can, replace&nbsp;<em>mysite</em>&nbsp;with a comma-separated list of sites, or with&nbsp;<em>all</em>to operate on all configured sites. e.g.</p>
<p><code>wordshell site1,site2 akismet --listupdates</code></p>
<p><code>wordshell all akismet --listupdates</code></p>
<p><code>wordshell --listupdates</code></p>
<p>Or add &ndash;theme to work with themes, not plugins, or &ndash;core to work with core</p>
<p><code>wordshell mysite,site2 --listupdates --theme</code></p>
<p>Or add &ndash;everything to work with plugins, themes and WordPress core all at once:</p>
<p><code>wordshell mysite --listupdates --everything</code></p>
<p><a name="updaterestore"></a></p>
<h2>Update/restore plugins and themes</h2>
<p>In the below, replace&nbsp;<em>mysite</em>&nbsp;with&nbsp;<em>all</em>&nbsp;to operate on all configured sites. You can also use&nbsp;<em>all</em>&nbsp;as a plugin name.</p>
<p>Also, note that&nbsp;<em>&ndash;update</em>&nbsp;is optional and can be omitted; it is shown below only for clarity.</p>
<p><code>wordshell mysite akismet --update --latest</code></p>
<p><code>wordshell mysite all --update --latest</code></p>
<p>More advanced:</p>
<p># Use a zip you have downloaded yourself<br /><code>wordshell mysite mytheme --new=/home/me/mytheme-1.0.0.zip --update --theme</code></p>
<p># Specify a particular version<br /><code>wordshell mysite akismet --new=2.5.4 --donotrequirenew</code></p>
<p># Roll back to a previous version<br /><code>wordshell mysite contact-form-7 --rollback='2 days ago'</code></p>
<p># restores from present backup:<code><br />wordshell mysite contact-form-7 --restore</code></p>
<p># Only update active plugins:<code><br />wordshell mysite all --active --update --latest</code></p>
<p><a name="installetc"></a></p>
<h2>Install / activate / de-install / de-activate plugins/themes</h2>
<p><code>wordshell mysite akismet --install</code></p>
<p><code>wordshell mysite akismet --activate</code></p>
<p><code>wordshell mysite akismet --install --activate</code></p>
<p><code>wordshell mysite akismet --delete</code></p>
<p><code>wordshell mysite mytheme --theme --activate</code></p>
<h3>More advanced:</h3>
<p># Install and activate a zip you have downloaded yourself<br /><code>wordshell mysite myplugin --new=/home/me/myplugin-1.0.0.zip --install --activate</code></p>
<p><code># Delete all inactive themes<br />wordshell mysite all --inactive --delete --theme</code></p>
<p><code># Delete akismet from every site where it is unused<br />wordshell all akismet --inactive --delete</code></p>
<p>You do not need to specify &ndash;deactivate when you &ndash;delete ; that is automatically assumed. You can add &ndash;skipdeactivate to skip that step.<br /><a name="versioncontrol"></a></p>
<h2>Version and Change Control</h2>
<p># Roll back to a previously installed version of a plugin:<code><br />wordshell mysite contact-form-7 --rollback='2 days ago'</code></p>
<p># List all available roll-back versions<code><br />wordshell mysite --listrollbacks<br />wordshell mysite contact-form-7 --listrollbacks</code></p>
<p># Show and confirm what changes will happen before I update<code><br />wordshell mysite akismet --showchanges --confirm/</code></p>
<p># Show which themes are modified<code><br />wordshell mysite all --checkmod --theme</code></p>
<p># View modifications to a plugin<code><br />wordshell mysite akismet --checkmod=view</code></p>
<p><a name="core"></a></p>
<h2>Working with WordPress core</h2>
<p># Find version of WordPress on a site<code><br />wordshell mysite --list --core</code></p>
<p># Find all sites which need updating<br /><code>wordshell all --listupdates --core</code></p>
<p># Upgrade core<code><br />wordshell mysite --core --latest</code></p>
<p># Downgrade to a specific old version<br /><code>wordshell mysite --core --new=3.2.1</code></p>
<h2>Working with the WordPress database</h2>
<p># Dump out the database<br /><code>wordshell mysite --remotecli=dbdump</code></p>
<p># Search and replace<br /><code>wordshell mysite --database --searchandreplace=http://localhost/test^http://live.example.com</code></p>
<h2>Maintenance mode</h2>
<p>When successful, commands to change maintenance state give no output.</p>
<p><code>wordshell mysite --maintenancestate<br />wordshell all --maintenancestate<br />wordshell mysite --entermaintenance<br />wordshell mysite --exitmaintenance</code></p>
<p><a name="debug"></a></p>
<h2>Debugging the remote site</h2>
<p># Get a shell or FTP login<code><br />wordshell mysite --login</code></p>
<p># Show the remote site&rsquo;s PHP info<code><br />wordshell mysite --phpversion<br />wordshell mysite --phpinfo</code></p>
<p># Use WordShell&rsquo;s internal interface to poke around<code><br />wordshell mysite --remotecli</code></p>
<p><a name="hacking"></a></p>
<h2>Hacking inside WordShell</h2>
<p><code>cd ~/.wordshell ; ls<br />wordshell &lt;other options&gt; --debug<br />wordshell &lt;other options&gt; --debug --debug<br />wordshell --help</code></p>
</div>
</div>