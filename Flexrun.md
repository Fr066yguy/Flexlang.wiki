<html>
<body>
<!--StartFragment--><html><head></head><body><h1>flxrun Tutorial</h1><p>Learn how to run FlexLang programs from your terminal using <code inline="">flxrun</code>.</p><h2>📖 What Is flxrun?</h2><p><code inline="">flxrun</code> is a command-line launcher for FlexLang. It lets you execute <code inline="">.flx</code> scripts without manually typing the Python engine path every time.</p><p>For example:</p><pre><code class="language-powershell">flxrun hello.flx
</code></pre><p>Instead of typing:</p><pre><code class="language-powershell">py engine.py hello.flx
</code></pre><blockquote><p><strong>Note:</strong> <code inline="">flxrun</code> must be installed and configured in your system PATH. The launcher described here is the Windows version.</p></blockquote><hr><h2>🛠️ 1. Requirements</h2><p>Before starting, make sure you have:</p><ul><li><p>Python installed.</p></li><li><p>FlexLang downloaded to your computer.</p></li><li><p>The <code inline="">engine.py</code> file in your FlexLang folder.</p></li><li><p>A terminal such as PowerShell.</p></li></ul><p>You can check Python by running:</p><pre><code class="language-powershell">py --version
</code></pre><p>If Python is installed correctly, a version number should appear.</p><hr><h2>⚙️ 2. Create the flxrun Launcher</h2><p>This section explains how to create the Windows launcher.</p><h3>Step 1: Create a launcher folder</h3><p>Open PowerShell and run:</p><pre><code class="language-powershell">New-Item -ItemType Directory -Force "$HOME\FlexLangBin"
</code></pre><h3>Step 2: Create flxrun.cmd</h3><p>Run:</p><pre><code class="language-powershell">@'
@echo off
py "%USERPROFILE%\Desktop\Flexlang\engine.py" %*
'@ | Set-Content -Encoding ASCII "$HOME\FlexLangBin\flxrun.cmd"
</code></pre><p><strong>Important:</strong> This example assumes FlexLang is located at:</p><pre><code class="language-text">%USERPROFILE%\Desktop\Flexlang\engine.py
</code></pre><p>If your project is stored somewhere else, change the path inside <code inline="">flxrun.cmd</code> to match your actual <code inline="">engine.py</code> location.</p><h3>Step 3: Add the launcher folder to PATH</h3><p>Run this in PowerShell:</p><pre><code class="language-powershell">$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
$launcherPath = "$HOME\FlexLangBin"

if (($userPath -split ";") -notcontains $launcherPath) {
    [Environment]::SetEnvironmentVariable(
        "Path",
        (($userPath.TrimEnd(";") + ";" + $launcherPath).Trim(";")),
        "User"
    )
}
</code></pre><p>Close and reopen PowerShell so the updated PATH takes effect.</p><h3>Step 4: Test the launcher</h3><p>Run:</p><pre><code class="language-powershell">flxrun
</code></pre><p>If the launcher is configured correctly, FlexLang should start or display its usage behavior.</p><hr><h2>💻 3. Create Your First Program</h2><p>Create a file named <code inline="">hello.flx</code> containing:</p><pre><code class="language-flexlang">create player set "FlexLang"
say "Hello, {player}!"
</code></pre><p>Save the file somewhere easy to find, such as your Desktop.</p><p>Open PowerShell in that folder and run:</p><pre><code class="language-powershell">flxrun hello.flx
</code></pre><p>Expected output:</p><pre><code class="language-text">Hello, FlexLang!
</code></pre><hr><h2>📂 4. Run Programs from Any Folder</h2><p>Once <code inline="">flxrun</code> is configured, you can run scripts by supplying their paths.</p><p>For example:</p><pre><code class="language-powershell">flxrun "$HOME\Desktop\hello.flx"
</code></pre><p>You can also navigate to a project folder first:</p><pre><code class="language-powershell">cd "$HOME\Desktop\MyFlexProject"
flxrun main.flx
</code></pre><hr><h2>🧮 5. Run a Math Program</h2><p>Create <code inline="">math_test.flx</code>:</p><pre><code class="language-flexlang">create result set 10

result = result + 5
result = result * 2

say "Final result: {result}"
</code></pre><p>Run it:</p><pre><code class="language-powershell">flxrun math_test.flx
</code></pre><p>Expected final message:</p><pre><code class="language-text">Final result: 30
</code></pre><p>The math plugin may also print intermediate calculation output.</p><hr><h2>📦 6. Use Imports</h2><p>Suppose you have two files in the same project folder.</p><p><strong>helper.flx</strong></p><pre><code class="language-flexlang">say "Helper loaded!"
create bonus set 32
</code></pre><p><strong>main.flx</strong></p><pre><code class="language-flexlang">import "helper.flx"
say "Bonus: {bonus}"
</code></pre><p>Run the main file:</p><pre><code class="language-powershell">flxrun main.flx
</code></pre><p>Keep imported files within the project folder permitted by FlexLang's import plugin.</p><hr><h2>❌ 7. Troubleshooting</h2><h3><code inline="">'flxrun' is not recognized</code></h3><p>Possible causes:</p><ul><li><p>The launcher folder is not in PATH.</p></li><li><p>You have not reopened PowerShell.</p></li><li><p><code inline="">flxrun.cmd</code> was saved in the wrong folder.</p></li></ul><p>Check that this file exists:</p><pre><code class="language-powershell">Test-Path "$HOME\FlexLangBin\flxrun.cmd"
</code></pre><p>A result of <code inline="">True</code> means the file exists at that location.</p><h3>Python cannot find engine.py</h3><p>Check that the path inside <code inline="">flxrun.cmd</code> matches your actual FlexLang installation.</p><p>You can bypass the launcher by running:</p><pre><code class="language-powershell">py "$HOME\Desktop\Flexlang\engine.py" "$HOME\Desktop\hello.flx"
</code></pre><p>Change the paths if your files are stored elsewhere.</p><h3>A plugin does not work</h3><ul><li><p>Check that the plugin exists inside <code inline="">features/</code>.</p></li><li><p>Check for Python syntax errors in the plugin.</p></li><li><p>Read the terminal output for error messages.</p></li><li><p>Confirm that the syntax matches the plugin's supported commands.</p></li></ul><h3>The script cannot be found</h3><p>Check your current directory:</p><pre><code class="language-powershell">Get-Location
</code></pre><p>List the files:</p><pre><code class="language-powershell">Get-ChildItem
</code></pre><p>Make sure your <code inline="">.flx</code> file is in that folder, or provide its full path.</p><hr><h2>📌 Useful Commands</h2>
Command | Purpose
-- | --
py --version | Check Python
flxrun hello.flx | Run a FlexLang script
flxrun main.flx | Run a project's main script
Get-Location | Show the current directory
Get-ChildItem | List files in the current directory

<hr><h2>🎉 You're Ready!</h2><p>You now know how to configure <code inline="">flxrun</code>, execute <code inline="">.flx</code> files, use imports, and troubleshoot common setup issues.</p><p>For more information, visit the <a href="https://github.com/Fr066yguy/Flexlang">FlexLang GitHub repository</a>.</p><p><strong>FlexLang — Built with Python. Extended with plugins. Made to evolve.</strong></p></body></html><!--EndFragment-->
</body>
</html>