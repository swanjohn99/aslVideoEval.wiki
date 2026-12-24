<html>
<body>
<!--StartFragment--><p></p><h1><span>Browser Testing Guide</span></h1><h2><span>1. Overview</span></h2><p><span>ClipResponse provides a centralized browser test runner for executing browser-based functional, regression, accessibility, media, offline recovery and user-interface tests.</span></p><p><span>The browser test runner supports three environments:</span></p>
Target | Purpose
-- | --
local | Isolated local application testing
staging | Deployed staging environment smoke testing
prototype | Deployed prototype environment smoke testing

<h2><span>14. Source of truth</span></h2><p><span>The following repository files define the browser testing commands and registered suites:</span></p><ul><li><p><a href="https://github.com/swanjohn99/aslVideoEval/blob/main/package.json"><span>package.json</span></a></p></li><li><p><a href="https://github.com/swanjohn99/aslVideoEval/blob/main/scripts/browser-test-runner.mjs"><span>scripts/browser-test-runner.mjs</span></a></p></li></ul><p><span>Always use the following commands to obtain the latest registered suite inventory:</span></p><pre><code><span>npm run test:browser -- --target local --list
npm run test:browser -- --target staging --list
npm run test:browser -- --target prototype --list</span></code></pre><p><span>Last verified against main: December 24, 2026.</span></p><!--EndFragment-->
</body>
</html>