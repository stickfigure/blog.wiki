# December 26, 2011

<p>There are few APIs more painful to work with than the Facebook API.  As the author of a couple <a href="http://www.similarity.com/">deeply</a> <a href="http://www.mobca.st/">integrated</a> Facebook applications and an opensource <a href="http://batchfb.googlecode.com">Java integration library</a>, I suffer with it almost every day.  The problem is not that the API is buggy and inconsistent.  The problem is that Facebook <i>doesn't care</i> if the API is buggy and inconsistent.</p>

<p>I could pick from hundreds of examples from the last few years, but here's why Facebook wasted a couple hours of my valuable time today:</p>

<p>The Javascript SDK lets you subscribe to events 'auth.login' and 'auth.logout'.  They are <a href="https://developers.facebook.com/docs/reference/javascript/FB.Event.subscribe/">documented</a> like so:</p>

<ul><li>auth.login - fired when the user logs in</li>
<li>auth.logout - fired when the user logs out</li>
</ul><p>Pretty simple, right?  Of course it isn't.  In fact, auth.logout fires when you log out <i>and when you log <b>in</b></i>.  Depending on how complicated your authentication system is, it may take you a couple hours of debugging to figure this out.</p>

<p>You might consider logging this as a bug in Facebook's issue tracker.  Lo and behold, someone already tried this:</p>

<ul><li>https://developers.facebook.com/bugs/291382317558560</li>
<li>https://developers.facebook.com/bugs/148271701940380</li>
</ul><p>According to Facebook, this broken behavior is <b>By Design</b>.  And watch Facebook's typical issue response flow:</p>

<ol><li>Close as <b>Won't Fix</b> without comment.</li>
<li>Ignore developer comments asking for clarification.</li>
<li>Developer posts a duplicate bug asking for clarification.</li>
<li>Close as <b>By Design</b> with a cryptic explanation.</li>
<li>Ignore developer comments asking for clarification.</li>
</ol><p>It's worth looking at the "explanation":  <i>If you look at the actual source instead of the minified source, the param "c" is really called "both", so that's totally correct. This is by design.</i>  This makes absolutely no sense to anyone outside of the Facebook bubble:  Facebook doesn't publish non-minified source for their javascript SDK.  They <a href="https://github.com/facebook/connect-js">used to</a>, but this project appears to be all but <a href="http://facebook.stackoverflow.com/questions/8621839/why-isnt-facebooks-connect-js-github-project-up-to-date/">abandoned</a>.  The production source has diverged significantly from the github source, which has been annotated "We have no plans to update this repository until December 2011."  Well it's xmas, where's my f*cking gift?</p>

<p>I wish this was an isolated incident, but nearly every experience I've had with the Facebook platform is equally unsatisfying.  Bugs are closed or simply ignored.  Of the issues which get a response, nearly always the first round is "need a repro case" even though the bug is *clearly* spelled out in the description.  Do I need to drive down to Palo Alto and type it in on your keyboard?</p>

<p>Another trick that Facebook's platform support engineers have learned is that bugs in "need repro" state automatically close after a week.  So even when you provide shell scripts that a 12 year-old could copy-paste to demonstrate the issue, all they need to do is wait you out and <i>your</i> little problem will simply go away.  Of course, when I tried to search for one of my issues to illustrate this point, here's what I get:</p>

![Something Went Wrong](https://raw.githubusercontent.com/wiki/stickfigure/blog/assets/The-Facebook-Platform-Is-A-Trainwreck/something_went_wrong.png)

<p>Sigh.  <i>Every little step is a struggle.</i></p>

<p>Edit: Second bug was a link to the wrong issue.  Fixed.</p>

[original](http://blorn.com/post/14840036960/the-facebook-platform-is-a-trainwreck-example)