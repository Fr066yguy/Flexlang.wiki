<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started with FlexLang</h1><p>Welcome to the official FlexLang documentation!</p><p>FlexLang is a Python-powered, plugin-based programming language designed to make scripting readable, flexible, and extensible. Its plugin system allows developers to add new language features without constantly modifying the core engine.</p><p>This guide covers downloading FlexLang, running your first program, and learning the basics.</p><hr><h2>📋 Requirements</h2><p>Before you begin, make sure you have:</p><ul><li><p>Windows or another platform supported by your Python setup.</p></li><li><p>Python 3 installed.</p></li><li><p>A downloaded copy of FlexLang.</p></li><li><p>A terminal, such as Windows PowerShell.</p></li><li><p>A text editor, such as Notepad.</p></li></ul><p>Some optional plugins may require additional Python packages.</p><hr><h2>1. Install Python</h2><p>Download Python from the official website:</p><p><strong><a href="https://www.python.org/downloads/">https://www.python.org/downloads/</a></strong></p><p>After installing Python on Windows, open PowerShell and run:</p><pre><code class="language-powershell">py --version
</code></pre><p>You should see your installed Python version.</p><p>If the command is not recognized, check that Python is installed correctly and that its launcher is available.</p><hr><h2>2. Download FlexLang</h2><p>Open the official GitHub repository:</p><p><strong><a href="https://github.com/Fr066yguy/Flexlang">https://github.com/Fr066yguy/Flexlang</a></strong></p><p>Follow these steps:</p><ol><li><p>Click the <strong>Code</strong> button.</p></li><li><p>Select <strong>Download ZIP</strong>.</p></li><li><p>Wait for the download to finish.</p></li><li><p>Extract the ZIP archive.</p></li></ol><p>The extracted folder is named:</p><pre><code class="language-text">Flexlang - Main
</code></pre><p>Keep this folder somewhere easy to find, such as your Desktop.</p><p>Your folder should contain files such as <code inline="">engine.py</code> and the <code inline="">features</code> directory.</p><hr><h2>3. Open the FlexLang Folder</h2><p>If you extracted the folder to your Desktop, open PowerShell and run:</p><pre><code class="language-powershell">cd "$HOME\Desktop\Flexlang - Main"
</code></pre><p>The quotation marks are important because the folder name contains spaces.</p><p>To check that you're in the correct folder, run:</p><pre><code class="language-powershell">Get-ChildItem
</code></pre><p>You should see the FlexLang project files, including <code inline="">engine.py</code>.</p><p><strong>If you extracted the folder somewhere else</strong>, change the path to match your actual location.</p><hr><h2>4. Understand the Project Structure</h2><p>A typical FlexLang installation may contain files similar to these:</p><pre><code class="language-text">Flexlang - Main/
├── engine.py
├── studio.py
├── selftest.py
├── FLEXLANG_GUIDE.txt
├── features/
│   ├── create.py
│   ├── math.py
│   ├── say.py
│   └── ...
├── README.md
├── LICENSE
└── .gitignore
</code></pre><p>The exact contents may differ between versions.</p>
File or folder | Purpose
-- | --
engine.py | Runs FlexLang programs and loads plugins
features/ | Contains Python plugins that provide language features
studio.py | Starts FlexLang Studio
selftest.py | Runs project self-tests
FLEXLANG_GUIDE.txt | Additional project documentation
README.md | Main GitHub project description
LICENSE | Explains the terms for using the source code

<p>Keep <code inline="">engine.py</code> and <code inline="">features/</code> together so the engine can load its plugins.</p><hr><h2>5. Run FlexLang</h2><p>There are two ways to run a FlexLang script.</p><h3>Method A: Run the engine directly</h3><p>First, open PowerShell in the <code inline="">Flexlang - Main</code> folder.</p><p>Create a file named <code inline="">hello.flx</code> in that folder, then run:</p><pre><code class="language-powershell">py engine.py hello.flx
</code></pre><p>This tells Python to run <code inline="">engine.py</code> and pass <code inline="">hello.flx</code> as the program to execute.</p><h3>Method B: Use flxrun</h3><p>If you have configured the <code inline="">flxrun</code> launcher, you can run:</p><pre><code class="language-powershell">flxrun hello.flx
</code></pre><p>This is a shorter alternative to running the engine directly.</p><p>The launcher must point to the correct <code inline="">engine.py</code> location, and its folder must be available through your system PATH.</p><p>See the <strong>flxrun Tutorial</strong> wiki page for setup instructions.</p><hr><h2>6. Create Your First FlexLang Program</h2><p>Let's create a simple program.</p><h3>Step 1: Create a file</h3><p>Inside <code inline="">Flexlang - Main</code>, create a new file named:</p><pre><code class="language-text">hello.flx
</code></pre><p>Make sure it ends in <code inline="">.flx</code>, not <code inline="">.txt</code>.</p><p>If you're using Notepad, choose <strong>Save as type: All files</strong> when saving.</p><h3>Step 2: Write your code</h3><p>Paste this into <code inline="">hello.flx</code>:</p><pre><code class="language-flexlang">create player set "FlexLang"
say "Hello, {player}!"
</code></pre><p>Save the file.</p><h3>Step 3: Run the program</h3><p>In PowerShell, run:</p><pre><code class="language-powershell">py engine.py hello.flx
</code></pre><p>Or, if you configured the launcher:</p><pre><code class="language-powershell">flxrun hello.flx
</code></pre><p>Expected output:</p><pre><code class="language-text">Hello, FlexLang!
</code></pre><p>If you see an error, check that the <code inline="">create</code> and <code inline="">say</code> plugins are present and loaded.</p><p>Congratulations! You've run your first FlexLang program.</p><hr><h2>7. Learn Variables and Math</h2><p>Variables store information that your program can use later.</p><p>Create a file named <code inline="">math_example.flx</code>:</p><pre><code class="language-flexlang">create score set 10

score = score + 5

say "Your score is {score}"
</code></pre><p>Run it:</p><pre><code class="language-powershell">flxrun math_example.flx
</code></pre><p>Expected final message:</p><pre><code class="language-text">Your score is 15
</code></pre><p>The math plugin may also display intermediate calculation output.</p><hr><h2>8. Work with Lists</h2><p>Lists allow you to store multiple values in one variable.</p><p>Create a file named <code inline="">list_example.flx</code>:</p><pre><code class="language-flexlang">list.create inventory
list.add inventory "Iron"
list.add inventory "Copper"
list.show inventory
</code></pre><p>Run it:</p><pre><code class="language-powershell">flxrun list_example.flx
</code></pre><p>Expected list contents:</p><pre><code class="language-text">inventory = ['Iron', 'Copper']
</code></pre><p>These instructions require the lists plugin to be installed and working.</p><hr><h2>9. Run FlexLang Studio</h2><p>FlexLang includes a <code inline="">studio.py</code> file for its Studio application.</p><p>From the project directory, try:</p><pre><code class="language-powershell">py studio.py
</code></pre><p>If the application requires additional packages, install the dependencies documented by your version of FlexLang.</p><hr><h2>10. Run the Self-Tests</h2><p>If your downloaded version includes <code inline="">selftest.py</code>, you can try:</p><pre><code class="language-powershell">py selftest.py
</code></pre><p>Run this from the project directory.</p><p>If a test fails, read the error message carefully. It may indicate a missing dependency, an incompatible Python version, or a problem with a feature.</p><hr><h2>11. Troubleshooting</h2><h3><code inline="">flxrun</code> is not recognized</h3><p>The launcher may not be configured, or its directory may not be on PATH.</p><p>Use the engine directly as a workaround:</p><pre><code class="language-powershell">py engine.py hello.flx
</code></pre><h3>Python cannot find <code inline="">engine.py</code></h3><p>Check your current directory:</p><pre><code class="language-powershell">Get-Location
</code></pre><p>List the files:</p><pre><code class="language-powershell">Get-ChildItem
</code></pre><p>If <code inline="">engine.py</code> is missing, navigate to the correct <code inline="">Flexlang - Main</code> folder.</p><h3>The <code inline="">.flx</code> file cannot be found</h3><p>Make sure the script is in the current directory, or supply its full path.</p><p>For example:</p><pre><code class="language-powershell">py engine.py "$HOME\Desktop\hello.flx"
</code></pre><p>This example assumes <code inline="">engine.py</code> is in the current directory and <code inline="">hello.flx</code> is on your Desktop.</p><h3>A command or feature does not work</h3><p>Check that:</p><ul><li><p>The required plugin exists in <code inline="">features/</code>.</p></li><li><p>The plugin loads without errors.</p></li><li><p>Your syntax matches what the plugin supports.</p></li><li><p>The script uses the <code inline="">.flx</code> extension.</p></li></ul><h3>The imported file cannot be found</h3><p>Make sure the imported file exists and that its location follows the restrictions implemented by the import plugin.</p><hr><h2>12. What to Learn Next</h2><p>Once you can run FlexLang programs, continue with these guides:</p><ol><li><p><strong>Syntax Guide</strong> — learn how FlexLang code is structured.</p></li><li><p><strong>Variables</strong> — create and update variables.</p></li><li><p><strong>Math</strong> — perform calculations.</p></li><li><p><strong>Lists</strong> — store and manage collections.</p></li><li><p><strong>Conditions</strong> — make decisions in programs.</p></li><li><p><strong>Imports</strong> — reuse code from other <code inline="">.flx</code> files.</p></li><li><p><strong>Plugin Development</strong> — create your own language features.</p></li></ol><hr><h2>🎉 You're Ready!</h2><p>You've learned how to download FlexLang, open the <code inline="">Flexlang - Main</code> folder, run scripts, and try some basic features.</p><p>Start with small programs, experiment with plugins, and build something of your own.</p><p><strong>Official repository:</strong> <a href="https://github.com/Fr066yguy/Flexlang">https://github.com/Fr066yguy/Flexlang</a></p><p><strong>Next page:</strong> Syntax Guide</p><p><em>FlexLang — Built with Python. Extended with plugins. Made to evolve.</em></p></body></html><!--EndFragment-->
</body>
</html>