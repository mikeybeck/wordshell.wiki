
<div id="post-20" class="post-20 page type-page status-publish hentry">
<div class="post-entry">
<p>Once you&rsquo;ve got WordShell, here&rsquo;s how to get going:</p>
<h2>The 2-Minute Version</h2>
<ul>
<li>You need a command-line &ndash; in particular the bash shell. You probably already have it.</li>
<li>Run &ldquo;wordshell &ndash;checkrequirements&rdquo; and/or &ldquo;wordshell &ndash;checkrequirements &ndash;debug&rdquo;</li>
<li>At a basic level, you need these commands: lftp, zip/unzip ; for full operation add in diff/patch and php. If your WP sites are on your local machine, then add in rsync too.</li>
<li>Head over to our documentation pages to see what you can do; or run &ldquo;wordshell &ndash;help&rdquo;.</li>
</ul>
<h2>The Longer Version</h2>
<p>To run WordShell, you need to have a POSIX-type command-line. That means something like:</p>
<ul>
<li>Linux (e.g. Ubuntu, Fedora, Mint, CentOS, Gentoo, etc.)</li>
<li>BSD (e.g. FreeBSD, OpenBSD, DragonFly BSD, NetBSD)</li>
<li>Solaris</li>
<li>Mac OS X</li>
<li>Windows, with the Cygwin tools</li>
</ul>
<p>In particular, you will need to have the bash shell installed (this is already installed on all Linux and Cygwin systems, and most others too).</p>
<p>There are a few other components that are needed, or helpful. If WordShell finds something missing, it will let you know. It will always try to use the tools available on your system before complaining.</p>
<p>To test out what you are missing, run &ldquo;wordshell &ndash;checkrequirements&rdquo; or &ldquo;wordshell &ndash;checkrequirements &ndash;debug&rdquo;. All being well, you will get a response like this:</p>
<pre>[root@home ~]# wordshell --checkrequirements
Working diff was found
Working patch was found
Working php was found
Working vi was found
Working lftp was found
Working curl was found
Working wget was found
Working rsync was found
Working unzip was found
Working zip was found
Working w3m was found
All is well - you can run wordshell with 100% of available features</pre>
<p>Not all of those components are required; some simply make things happen more efficiently (such as rsync).</p>
<p>If you are missing anything, then you can use you system&rsquo;s package manager to install it.&nbsp; If you&rsquo;ve got something installed, but&nbsp;WordShell did not find it, then you can do one of these two things:</p>
<ol>
<li>Open up wordshell in your favourite text editor, and at the top you&rsquo;ll find the places where WordShell is searching for them. Edit that list so that they can be found on your system.</li>
<li>Or: check your $PATH variable</li>
</ol>
<p>Once you&rsquo;ve got those things installed, you are ready to go. Now head over to our documentation pages to see what you can do; or run &ldquo;wordshell &ndash;help&rdquo; to get the included help.</p>
</div>
</div>
</div>
</div>
</div>