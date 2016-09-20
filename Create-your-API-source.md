```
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