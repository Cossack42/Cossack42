<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Cossack42/Cossack42/main/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/Cossack42/Cossack42/main/assets/banner-light.svg" width="830" alt="Ismail Ryabchuk. Illustration: a spike raster whose ticks resolve into the name, above a line tracing decoded cursor velocity.">
  </picture>
</p>

I'm a second-year Computer Science with AI student at the University of Southampton, on a first-class average. Most of my work so far has been high in the stack: an AI scheduling startup, multi-agent data pipelines, web products. I'm now working my way down it, towards signal processing on constrained hardware under real-time deadlines, because that is where brain-computer interfaces live.

## Now: a neural decoder that has to fit on a microcontroller

[neural-decoder](https://github.com/Cossack42/neural-decoder) turns spikes recorded from primate sensorimotor cortex into cursor velocity, using the open [O'Doherty and Sabes reaching dataset](https://doi.org/10.5281/zenodo.583331). I'm building it twice: offline in Python, to understand the maths on real recordings, then in fixed-point C on a Raspberry Pi Pico 2, whose RISC-V cores have no floating-point unit. An implant has to run this chain on a small chip, within milliseconds, every time. I want to learn where the hard parts are.

| Stage | Where it stands |
|---|---|
| Recording, binned at 50 ms | 818 s, 141 of 192 channels kept, 16,355 bins |
| Ridge baseline in NumPy, 10-bin causal window | Test R² 0.554 (vx), 0.623 (vy) |
| Kalman filter | Next |
| Fixed-point C on the Pico 2 | After that: latency, memory, throughput |

Every headline number is [logged](https://github.com/Cossack42/neural-decoder/blob/main/docs/results.md) with the commit or script that reproduces it. The [weekly logs](https://github.com/Cossack42/neural-decoder/tree/main/docs/log) record what broke, what I learned and exactly where I used AI tools.

## Shipped

- **A multilingual concept dictionary, as the only engineer on the pipeline.** At KOIOS Master Data in summer 2026 I standardised 60+ international standards sources (ISO, IEC, UNECE, buildingSMART) into 200K+ concepts across 30 languages for a production database. I ran up to 11 Claude Code agents in parallel under a spec, delegate, verify, reconcile workflow with adversarial review gates, and was offered a full-time role at the end.
- **[MemVis](https://memvis.org), an AI scheduling startup.** I founded it and led it as CEO from 2024 to 2026. The student beta reached 55 users in its first week, then 50 survey responses and a round of customer interviews drove a pivot to founders. I took the scheduling engine, an OR-Tools CP-SAT solver built with my co-founder, from a local prototype to a multi-user deployment and delivered two paid bespoke builds before handing over.
- **Code that ran on the International Space Station.** I wrote the Python that my team, NCS Orbit, flew for ESA's Astro Pi Mission Space Lab in 2024. It estimated the station's orbital speed from image metadata and the haversine formula: 7.75 km/s against a true 7.66 km/s. See [AstroPI](https://github.com/Cossack42/AstroPI).
- **A pull request merged into CERN ATLAS tooling, at 16.** On a placement at the Rutherford Appleton Laboratory I extended PrMon, the resource monitor used on the ATLAS experiment, to plot several datasets together. See [HSF/prmon #232](https://github.com/HSF/prmon/pull/232).

Also: in the M3 Challenge I led a team of five that modelled UK homelessness with an SEIR epidemic model, in a field of 815 teams ([report and code](https://github.com/Cossack42/M3-Modelling-Challenge)), and I built [BidShield](https://github.com/Cossack42/bidshield), an ad-bidding agent with a human in the loop, in a day at the Cursor x Thrad London Hackathon. I won the J.P. Morgan work experience hackathon as team lead and system architect ([repo](https://github.com/Cossack42/JPMC-WE-Summer-Dashboard-MVP)), migrated production API endpoints in Java at Société Générale, and placed 3rd in the WCIB / Bank of England AI essay competition (London, 2024).

## Tools

Python, Java, JavaScript, SQL and MATLAB. NumPy, Pandas and Matplotlib for data, Playwright and BeautifulSoup for scraping, MySQL and PostgreSQL underneath, Flask and Railway to ship, and Claude Code for multi-agent orchestration. Next up: C and FreeRTOS on RISC-V, for the decoder's move to the Pico 2.

## Get in touch

I'm looking for a summer 2027 internship or research placement, ideally in neural interfaces, embedded or neuromorphic machine learning, or AI systems. Email [ismailryabchuk@gmail.com](mailto:ismailryabchuk@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/ismailryabchuk/). I'm based in London and Southampton.

<sub>The banner is an illustration, not data. The real recordings are plotted in <a href="https://github.com/Cossack42/neural-decoder">neural-decoder</a>.</sub>
