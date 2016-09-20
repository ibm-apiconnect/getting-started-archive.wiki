Source in WP of page http://developer.ibm.com/apiconnect/getting-started/create-your-api/.

## HTML

```html
<div class="page-nav">
    <div class="pn-columns pn-grid-listing">
        <a href="http://developer.ibm.com/apiconnect/getting-started/create-your-api/" class="pn-col-6-2 active create" title="Create Your API">Create Your API</a>
        <a href="http://developer.ibm.com/apiconnect/getting-started/run-your-api/" class="pn-col-6-2 run" title="Run Your API">Run Your API</a>
        <a href="http://developer.ibm.com/apiconnect/getting-started/publish-your-api-to-bluemix/" class="pn-col-6-2 publish" title="Publish Your API to Bluemix">Publish Your API to Bluemix</a> 
    </div> 
</div>

<div class="getting-started">    
    <div id="create" class="instruction-section pn-columns pn-grid-listing">
        <section class="instruction"> 
            <div class="circle">
                <img src="http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2014/03/download.png" class="download-icon" alt="Install API Connect">
            </div>   

            <div class="content-section">      
                <h3 class="instruction-header">Install on Your Laptop</h3>
                <div class="prereq-content">
                    <h4>Install Node</h4>
                    <h5>Mac and Linux</h5>
                    <p class="instruction-content">If you haven't already done so, install <a href="https://nodejs.org/en/download/" class="links" title="Node.js" target="_blank">Node.js</a>.  </p>
<p><strong>NOTE:</strong> API Connect supports the current Node.js long-term support (LTS) version, but we expect it to run on more recent Node versions as well, though they may not yet be officially supported.  </p>
                </div>

                <div class="prereq">
                    <div class="prereq-content">
                        <h5>Windows</h5>
                        <p>Install version 3 of npm by entering the following command:</p>
                        <div class="code-snippet">
                            <pre class="code-command"><span class="prompt">$</span> npm install -g npm</pre>
                        </div>
                        <p>Then ensure the npm command uses the correct version:</p>
                        <div class="code-snippet">
                            <pre class="code-command"><span class="prompt">$</span> npm -v</pre>
                        </div>
                        <p>If the version shown is not 3.x.x, then edit your system PATH to ensure that <code>C:\Users\username\AppData\Roaming\npm</code> supersedes any other entries.</p>  
                    </div>

                    <p>For more information, visit the <a href="http://www.ibm.com/support/knowledgecenter/SSMNED_5.0.0/com.ibm.apic.toolkit.doc/tapim_cli_install.html?lang=en" title="Knowledge Center" class="links" target="_blank">knowledge center</a>.</p>
                </div>

                <div class="divider"></div>

                <h4>Install IBM API Connect (All Platforms)</h4>
                <div class="code-snippet">
                    <pre class="code-command"><span class="prompt">$</span> npm install -g apiconnect</pre>
                </div> 
                <!--<p class="instruction-content">If you cannot use the npm install, <a href="" class="links" title="Download API Connect" target="_blank">download API Connect</a>.</p> -->
                <!--<p class="instruction-content">* You'll also need a standard C compiler and Python. For more information, see <a href="https://infocenters.hursley.ibm.com/apimgmt/vNext/help/topic/com.ibm.apic.toolkit.doc/tapim_cli_install.html" class="links" title="Installing the Toolkit" target="_blank">Installing the Toolkit</a>.</P>-->
                <div class="instruction-list">
                    <p class="instruction-content">This installs:</P>
                    <ul>
                        <li>API Connect Developer Toolkit, that includes the <code>apic</code> command-line tool and the API Designer visual tool</li>
                        <li>LoopBack Node.js framework</li>
                        <li>API Connect Micro Gateway</li>
                    </ul>
                </div>
            </div>
        </section>

        <section class="instruction"> 
            <div class="circle">
                <img src="http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2014/03/folder.png" class="project-icon" alt="Create an API Connect Project">
            </div>  

            <div class="content-section">
                <h3 class="instruction-header">Create an API</h3>
                <p class="instruction-content">Create a simple LoopBack application.</p>
                <div class="code-snippet">
<pre class="code-command"><span class="prompt">$</span> apic loopback
<span class="prompt">[?]</span> What's the name of your application? <span class="input">my-notes</span>
<span class="prompt">[?]</span> Enter name of the directory to contain the project: <span class="input">my-notes</span>
    create my-notes/
<span class="secondary-info">info</span> change the working directory to my-notes
<span class="prompt">[?]</span> What kind of application do you have in mind? <span class="secondary-info">(Use arrow keys)</span>
  empty-server (An empty LoopBack API, without any configured models or datasources)
  hello-world (A project containing a controller, including a single vanilla Message 
  and a single remote method)
<span class="prompt">> notes (A project containing a basic working example, including a memory database) </span>
    
I'm all done. Running npm install for you to install the required dependencies. 
If this fails, try running the command yourself.</pre>
                </div>
                <p class="instruction-content">The tool displays a number of messages as it creates all the necessary files and directories for your API.</p>
            </div>
        </section>

        <section class="instruction"> 
            <div class="circle">
                <img src="http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2016/03/launch.png" class="launch-icon" alt="Open API Designer">
            </div>  

            <div class="content-section">
                <h3 class="instruction-header">Start the API Designer</h3>
                <p class="instruction-content">Go to the project directory and start the API Designer.</p>
                <div class="code-snippet">
                    <pre class="code-command"><span class="prompt">$</span> <span class="input">cd my-notes</span>
<span class="prompt">$</span> <span class="input">apic edit</span>
Express server listening on http://127.0.0.1:9000</pre>
                </div>
                <p class="instruction-content">You'll see the Bluemix login screen. Log in with your IBM Bluemix ID and password. </p>
                <p class="instruction-content">If you have not yet registered, <a href="https://console.ng.bluemix.net/registration/" class="links" title="Register for Bluemix" target="_blank">register for Bluemix</a>. You'll see the API Designer after logging in.</p>  
                <img src="http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2014/03/api_designer_screen.png" class="screenshot api-designer-screen" alt="API Designer">
            </div>
        </section>
    </div>

    <div class="pagination">
        <a href="http://developer.ibm.com/apiconnect/getting-started/run-your-api/" class="next" title="Run Your API">
            <span class="next-link-text">Run Your API</span>
        </a>
    </div>

    <a href="#0" class="back-to-top">Top</a>
</div>
```

## CSS

```css
/* Page Nav */
.page-nav {
  	overflow: hidden;
  	margin: 0 auto;
  	max-width: 920px;
  	margin-top: 40px;
  	padding: 0 20px;
}

.page-nav a.active { 
  	color: #fff;
  	background-color: #4b68fa;
}

.create, .run, .publish {
  	width: 100%;
  	font-size: 16px;
 	padding: 14px;
  	text-align: center;
  	color: #4b68fa;
  	background-color: rgba(255, 255, 255, 0);
    border: 1px solid #4b68fa;
 	transition: background 0.2s ease-in-out;
    -webkit-transition: background 0.2s ease-in-out;
    -moz-transition: background 0.2s ease-in-out;
    -o-transition: background 0.2s ease-in-out;
}

.create:hover, .run:hover, .publish:hover {
  	text-decoration: none;
 	color: #fff;
  	background-color: #4b68fa;
}

/* Links */
a.links {
 	font-weight: 500;
  	transition: color 0.1s ease-in-out;
    -webkit-transition: color 0.1s ease-in-out;
    -moz-transition: color 0.1s ease-in-out;
    -o-transition: color 0.1s ease-in-out;
}

a.links:hover {
 	text-decoration: underline; 
  	color: #8196fc;
}

/* Circle Icons */
.circle {
  	position: relative;
  	top: 46px;
  	right: 40px;
	margin-left: 20px;
	width: 60px;
  	height: 60px;
  	border-radius: 60px;
  	border: 2px solid #4b68fa;
  	background-color: #6f86fb;
}

.download-icon {
 	position: absolute;
  	top: 16px;
  	left: 19px;
  	width: 20px;
  	height: 23px;
}

.project-icon {
 	position: absolute;
  	top: 16px;
  	left: 15px;
  	width: 28px;
  	height: 22px;
}

.launch-icon {
 	position: absolute;
  	top: 14px;
  	left: 14px;
  	width: 28px;
  	height: 22px;
}

.play-icon {
 	position: absolute;
  	top: 16px;
  	left: 22px;
  	width: 17px;
  	height: 22px;
}

.publish-icon {
 	position: absolute;
  	top: 16px;
  	left: 14px;
  	width: 30px;
  	height: 21px;
}

.explore-icon {
 	position: absolute;
  	top: 14px;
  	left: 14px;
  	width: 28px;
}

/* Content */
.getting-started {
  	margin: 0 auto;
  	max-width: 920px;
  	margin-bottom: 40px;
  	padding: 0 20px;
}

.emphasis {
 	font-weight: 600;
}

.upper-case {
	text-transform: uppercase;  
}

.instruction-section {
  	position: relative;
  	margin: 0 auto;
  	overflow: hidden;
}

.instruction {
  	padding-left: 20px;
}

.content-section {
 	margin-left: 60px; 
}

.content-section h4 {
 	font-size: 16px;
  	font-weight: 500;
}

.content-section ul {
	line-height: 1.8em;  
}

.content-section li {
 	list-style-type: square;
    list-style-position: outside;
}

.content-section .nested-list {
 	margin-bottom: 20px; 
}

.content-section .nested-list li {
    list-style-type: circle;
}

.instruction-header {
  	font-size: 20px;
  	font-weight: 500;
  	color: #42465b;
  	padding: 0;
}

.instruction-list ul {
	margin-bottom: 0;  
}

.prereq-content {
 	margin-bottom: 30px; 
}

.prereq-content h5 {
 	font-size: 14px;
  	font-weight: 600;
}

.divider {
 	width: 100%;
  	height: 1px;
  	background: #e4e5ed;
  	margin-top: 30px;
  	margin-bottom: 30px;
}


/* Screenshots */
.screenshot {
  	margin-bottom: 14px;  
}

.api-designer-screen {
 	width: 580px;
  	height: 248px;
}

.api-designer-msg-screen {
 	width: 264px;
  	height: 76px;
}

.apic-tile {
 	width: 150px;
  	height: 162px;
}

.create-manage-screen {
 	width: 554px;
  	height: 196px;
}

.explore-icon-screen {
  	position: relative;
 	width: 100px;
  	height: 39px;
  	top: 14px;
  	left: 4px;
}

/* Code Snippet */
.code-snippet {
 	display: block;
  	padding: 16px;
  	margin-bottom: 20px;
  	background-color: #f6f7ff;
  	border: 1px solid #e4e5ed;
}

code {
 	display: inline-block;
    padding: 0 4px;
  	font-size: 14px;
    border: 1px solid #e4e5ed;
    -webkit-border-radius: 2px;
    border-radius: 2px;
    background: #f6f7ff; 
}

pre {
    font-family: "Source Code Pro", Monaco, "Andale Mono", "Courier New", Courier, monospace;
    background: none;
    font-size: 14px;
    line-height: 1.8;
    margin-bottom: 0;
  	padding: 0;
    max-width: 100%;
    overflow: auto;
}

.code-command {
  	display: block;
  	font-weight: 500;
  	color: #42465b;
}

.prompt {
 	color: #5596e6; 
}

.input {
  	color: #5aa700;
}	

.secondary-info {
	color: #8a8fa7;  
}

/* Back to top */
.back-to-top {
  	display: inline-block;
  	width: 50px;
  	height: 50px;
  	position: fixed;
  	bottom: 80px;
  	right: 20px;
  	overflow: hidden;
  	text-indent: 100%;
  	white-space: nowrap;
  	background: rgba(75, 104, 250, 0.8) url("http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2014/03/up_arrow.png") no-repeat center 50%;
  	background-size: 16px 11px;
 	border-radius: 50px;
  	visibility: hidden;
  	opacity: 0;
  	transition: opacity .3s 0s, visibility 0s .3s;
  	-webkit-transition: opacity .3s 0s, visibility 0s .3s;
 	-moz-transition: opacity .3s 0s, visibility 0s .3s;
}

.back-to-top.arrow-is-visible, .back-to-top.arrow-fade-out, .no-touch .back-to-top:hover {
  	transition: opacity .3s 0s, visibility 0s 0s;
  	-webkit-transition: opacity .3s 0s, visibility 0s 0s;
  	-moz-transition: opacity .3s 0s, visibility 0s 0s;
}

.back-to-top.arrow-is-visible {
  	visibility: visible;
  	opacity: 1;
}

.back-to-top.arrow-fade-out {
  	opacity: .5;
}

.no-touch .back-to-top:hover {
  	background-color: #4b68fa;
  	opacity: 1;
}

/* Pagination */

.pagination {
 	margin: 0 auto;
  	margin-top: 20px;
  	height: 20px;
	overflow: hidden;
}

.prev-link-text {
 	margin-left: 24px; 
}

.prev {
 	float: left; 
  	font-weight: 500;
  	background: url("http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2016/03/arrow_prev.png") no-repeat left 50%;
    background-size: 14px 14px;
}

.next-link-text {
 	margin-right: 24px; 
}

.next {
 	float: right;
  	font-weight: 500;
  	background: url("http://developer.ibm.com/apiconnect/wp-content/uploads/sites/23/2016/03/arrow_next.png") no-repeat right 50%;
    background-size: 14px 14px;
}
```