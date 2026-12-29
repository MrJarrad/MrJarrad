I’m Jarrad Harvey, a designer working across product, UX, web design, commerce and brand identity. This is where I share the tools, websites and interactive projects I build. Several of these came out of building my own site, [jarrad.design](https://jarrad.design), where you’ll also find my client work.

I decide what each project is for, how it should work and look, and what to leave out. AI writes the code, and I review anything you’ll see or use before it goes live.

### [Figma Agent Handoff Toolkit](https://github.com/MrJarrad/figma-handoff-toolkit)

Carry Figma decisions into AI-built code and review where the build differs. The code is here to use.

### [Tally](https://github.com/MrJarrad/tally-analytics)

Cookieless analytics with visitor journeys, illustrated recommendations and visual showcases.

### [Canvas](https://github.com/MrJarrad/canvas-editor)

A visual CMS in development for editing content, layouts and design tokens on the page.

### [Squish](https://github.com/MrJarrad/squish-app)

Convert and compress images, video and Lottie, and see what each export saves. Still in development.

### [Capture](https://github.com/MrJarrad/capture-mac)

Capture screens, full web pages and recordings of interactions from the Mac menu bar. Still in development.

### [Hoverboard](https://github.com/MrJarrad/hoverboard)

A Back to the Future Part II hoverboard built in Three.js as a portfolio easter egg.

### Discipline

A Claude plugin for getting work done with AI without having to direct every step.

I kept repeating the same instructions about how to research a change, build it and show me the result. I wanted to ask for a design critique or a build and have enough to judge it when it came back.

Discipline picks the skills, model and effort for each request. A critique can draw on UX, visual design or motion, depending on the question. For a build, the work comes back with the outcome up front and a live preview where one is available. When I correct something, the correction can be added to the plugin so it applies to the next project too.

There are 42 skills, nine of them for design. They’re guides written in Markdown, and Claude only loads the ones a job needs so it isn’t reading every rule for every task. Written instructions can still be missed, so 33 hooks run automatically while the work is happening. One stops a change from merging until it’s been reviewed separately from the build. Another notices when a button has been drawn by hand and the design system already has one. A further 47 scripts handle jobs that need to run the same way every time, such as going through a website preview at desktop and phone size and flagging anything that flashes, jumps or has gone missing.

Works with Claude Code and Claude Desktop. The hooks and scripts run on Node.js. The code is private.

### Outatime

A quick-draw game on my 404 page, inspired by the Café 80s arcade scene in Back to the Future Part II.

I wanted a wrong turn on the site to lead to a little arcade game. An outlaw walks into the street. Wait for the draw, react in time, and the next round gives you a little less time to do it again. With Time Circuits on, the outlaw rides in on the hoverboard.

The western scene is pixel art drawn in code, so there are no image files to load. The music is generated in the browser, while the gunshots, footsteps and wind are recordings reduced to 8-bit. The sound only loads when you press play.

A fan project with no link to the film or its makers.
