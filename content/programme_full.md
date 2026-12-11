---
title: "CHR2027 Programme"
layouttype: "single" 
---


<style>
/* CSS TABS */
/* modified from https://codepen.io/markcaron/pen/MvGRYV */
/* - NOTE THAT THEY REQUIRE A LITTLE JAVA TO FUNCTION PROPERLY, which is written at the END of programme.md*/

/* interaction part of CSS */
.tabset > input[type="radio"] {
  position: absolute;
  left: -200vw;
}

.tabset .tab-panel {
  display: none;
}

.tabset > input:first-child:checked ~ .tab-panels > .tab-panel:first-child,
.tabset > input:nth-child(3):checked ~ .tab-panels > .tab-panel:nth-child(2),
.tabset > input:nth-child(5):checked ~ .tab-panels > .tab-panel:nth-child(3),
.tabset > input:nth-child(7):checked ~ .tab-panels > .tab-panel:nth-child(4),
.tabset > input:nth-child(9):checked ~ .tab-panels > .tab-panel:nth-child(5),
.tabset > input:nth-child(11):checked ~ .tab-panels > .tab-panel:nth-child(6) {
  display: block;
}

/* Styling*/
.tabset > label { /* label */
  position: relative;
  display: inline-block;
  padding: 15px 15px 25px;
  border: 1px solid transparent;
  border-bottom: 0;
  cursor: pointer;
  font-weight: 600;
  font-size: 1.2em !important;
}

.tabset > label::after {
  content: "";
  position: absolute;
  left: 15px;
  bottom: 10px;
  width: 22px;
  height: 4px;
  background: #8d8d8d; /* inactive tab: color of line underneath tab*/
}

input:focus-visible + label {
  outline: 2px solid rgba(0,102,204,1);
  border-radius: 3px;
}

.tabset > label:hover,
.tabset > input:focus + label,
.tabset > input:checked + label {
  color: #60207f; /* active tab: color of label*/
}

.tabset > label:hover::after,
.tabset > input:focus + label::after,
.tabset > input:checked + label::after {
  background: #60207f; /* active tab: color of line underneath tab */
}

.tabset > input:checked + label {
  border-color: #ccc;
  border-bottom: 1px solid #fff;
  margin-bottom: -1px;
}

.tab-panel {
  padding: 30px 0;
  border-top: 1px solid #ccc;
}
/* PROGRAMME STYLING in 'DETAILED VIEW' */
    .paper-entry {
        font-size: 1.15em;
        margin: 0;
        padding: 1rem 1.5rem;
        border-left: 1px solid rgba(0,0,0,0.1);
        border-right: 1px solid rgba(0,0,0,0.1);
    }
    .paper-entry:last-child {
        border-bottom: 1px solid rgba(0,0,0,0.1);
        border-radius: 0 0 8px 8px;
    }
    .paper-title {
        font-weight: 500;
    }

    .paper-authors {
        margin-left: 0;
        margin-top: 0em;
        display: block;
        font-style: italic;
        font-size: 0.9em;
    }
    .paper-type {
        font-size: 0.9em;
        vertical-align: super;
        margin-left: 0.25em;
    }
    .session-block {
        margin-bottom: 1.5rem;
        background: #fff;
        box-shadow: 0 2px 4px rgba(0,0,0,0.05);
    }
    .session-a h3 {
        background-color: #60207f;
        font-weight: 600;
        margin: 0;
        padding: 1rem 1.5rem;
        color: #fff;
        border-radius: 8px 8px 0 0;
        font-size: 1.25rem;
        line-height: 1.4;
    }
    .session-b h3 {
        background-color: #dcda07;
        font-weight: 600;
        margin: 0;
        padding: 1rem 1.5rem;
        color: #2a1033;
        border-radius: 8px 8px 0 0;
        font-size: 1.25rem;
        line-height: 1.4;
    }
    .session-a .paper-entry {
        background-color: rgba(96,32,127,0.04);
    }
    .session-b .paper-entry {
        background-color: rgba(220,218,7,0.08);
    }
    .session-a .paper-entry:nth-child(even) {
        background-color: rgba(96,32,127,0.08);
    }
    .session-b .paper-entry:nth-child(even) {
        background-color: rgba(220,218,7,0.16);
    }
    .session-c h3 {
        background-color: #8e5aa8;
        font-weight: 600;
        margin: 0;
        padding: 1rem 1.5rem;
        color: #fff;
        border-radius: 8px 8px 0 0;
        font-size: 1.25rem;
        line-height: 1.4;
    }
    .session-c .paper-entry {
        background-color: rgba(142,90,168,0.05);
    }
    .session-c .paper-entry:nth-child(even) {
        background-color: rgba(142,90,168,0.10);
    }
    .alt-session h3 {
        background: linear-gradient(45deg, #60207f, #dcda07);
        font-weight: 600;
        margin: 0;
        padding: 1rem 1.5rem;
        color: #fff;
        border-radius: 8px 8px 0 0;
        font-size: 1.25rem;
        line-height: 1.4;
    }
    .alt-session .paper-entry {
        background-color: rgba(96,32,127,0.03);
    }

    .meta-data { /* What is written underneath session A/B title e.g., zoom link, building number, chair */
        display: block;
        font-size: 1em;
        color: #fff;
        text-align: left;
        margin: 0;
        padding: 0rem 1rem 1rem; /* match the h3 padding */
        font-weight: 650;
    }

    /* Session A meta-data style */
    .session-a .meta-data {
        background-color: #60207f;
    }

    /* Session B meta-data style */
    .session-b .meta-data {
        background-color: #dcda07;
    }

    .session-b .meta-data {
        color: #2a1033;
    }
    .session-b .meta-section {
        border-right-color: rgba(42,16,51,0.5);
    }
    .session-b .meta-section:last-child {
        border-right: none;
    }
    .session-b .arrow-circle {
        color: #2a1033 !important;
    }

    /* Session C meta-data style */
    .session-c .meta-data {
        background-color: #8e5aa8;
    }

    /* Alt session meta-data style */
    .alt-session .meta-data {
        background: linear-gradient(45deg, #60207f, #dcda07);
    }

    .meta-data .separator {
    margin: 0 0.5rem;
    color: rgba(255,255,255,0.8);
    }

    /* the ' | ' text separator is only for viewers without this CSS; the border does the job here */
    .bordered-layout .separator {
        display: none;
    }

    .meta-item {
        display: flex;
        align-items: center;
        gap: 0.5rem;
    }

    /* bordered style */
    .bordered-layout {
        display: flex;
    }

    .meta-section {
        padding: 0 0.5rem;
        border-right: 2px solid rgba(255,255,255,0.7);
    }

    .meta-section:last-child {
        border-right: none;
}

    @media screen and (max-width: 768px) {
        .meta-data {
            font-size: 0.7em !important;
        }
    }
/* table made for the programme at the tob of the tabs */
.schedule-table {
    width: 100%;
    max-width: 1000px;
    border-collapse: separate;
    border-spacing: 0;
    text-align: left; 
    padding-left: 0;
    margin: 3rem 0;
}

.schedule-table tr {
    border-bottom: 100px solid #eee;
}

.schedule-table td {
    padding: 1rem;
    vertical-align: top;
}

.schedule-table .time {
    position: relative; /* Make this a relative container */
    width: 140px;
    font-family: monospace;
    color: #555;
    white-space: nowrap;
}

.schedule-table tr:first-of-type .time::before {
    content: "Time in GMT";
    position: absolute;
    top: -0.4rem; 
    left: 1rem;
    right: 0;
    font-size: 0.8rem;
    color: #999;
    text-align: left;
}

.schedule-table .highlight {
    font-weight: bold;
}

.schedule-table .location {
    font-size: 0.875rem;
    color: #383D43;
}

.schedule-table .location a {
    color: #383D43;
}

/* ZOOM CARDS - They are supposed to resemble the banners in venue.md, but with a twist to signal that they don't do exactly the same */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
  padding: 1rem 0 0 0;
  max-width: 1200px;
  margin: 0 auto;
}

.card {
  border-radius: 10px;
  transition: all 0.3s ease;
  overflow: hidden;
  background: white;
  border: 2px solid;
}

.session-a { border-color: var(--color3); }
.session-b { border-color: var(--color2); }

.card a {
  color: #333;
  text-decoration: none !important;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px;
  height: 100%;
}

.text-content {
  flex-grow: 1;
}

.zoom-indicator {
  font-weight: 600;
  font-size: 1.1rem;
  margin-bottom: 0.25rem;
  color: inherit;
}

.card span {
  display: block;
  font-size: 0.9rem;
  color: #666;
  margin-top: 0.25rem;
}

.arrow-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  margin-left: 10px;
  transition: all 0.3s ease;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.session-a .arrow-circle {
  background-color: #60207f;
  color: white;
}

.session-b .arrow-circle {
  background-color: #dcda07;
  color: white;
}

.card:hover {
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
  transform: translateY(-3px);
  border-color: rgba(96, 32, 127, 0.8); /* Slightly intensify the border colour */
}

@media (max-width: 768px) {
  .cards-grid {
    grid-template-columns: 1fr;
    gap: 0rem;
  }
  
  .arrow-circle {
    width: 28px;
    height: 28px;
  }
  
  .zoom-indicator {
    font-size: 1rem;
  }

  .card:hover {
    box-shadow: 0 5px 10px rgba(0, 0, 0, 0.1);
    transform: translateY(-1px);
  }
}

</style>
<!-- HTML FOR PROGRAMME -->
Programme for the [pre-conference workshops](#tuesday) on [Tuesday](#tuesday), 5 January 2027, and the main conference days on [Wednesday](#wednesday), [Thursday](#thursday), and [Friday](#friday), 6–8 January 2027.

The programme is subject to change. Rooms, session chairs, and keynote slots will be confirmed closer to the conference.

CHR2027 takes place at **University Place** (the Drum Building), The University of Manchester, 176 Oxford Road, Manchester. See [*Venue*](/venue/) for details, [*Keynote Speakers*](/keynotes/) for the announced keynotes, and [*Workshops*](/workshops/) for the pre-conference workshops.

<!-- DAYS -->
<div class="tabset">

  <!-- button creation -->
  <!-- TUE -->
  <input type="radio" name="tabset" id="tuesday" aria-controls="tuesday">
  <label for="tuesday">Tuesday</label>
  <!-- WED -->
  <input type="radio" name="tabset" id="wednesday" aria-controls="wednesday" checked>
  <label for="wednesday">Wednesday</label>
  <!-- THU -->
  <input type="radio" name="tabset" id="thursday" aria-controls="thursday">
  <label for="thursday">Thursday</label>
  <!-- FRI -->
  <input type="radio" name="tabset" id="friday" aria-controls="friday">
  <label for="friday">Friday</label>
   
  <!-- content -->
  <div class="tab-panels">
  <!-- TUE -->
    <section id="tuesday" class="tab-panel" alt="tab showing the schedule for tuesday">
    <h2 id="overview-tue" alt="Overview of Tuesday" style="font-weight:bold;">Tuesday, 5 January 2027 (Pre-conference workshops)</h2>
    <table class="schedule-table">
        <tr>
            <td class="time">09:00 - 09:30</td>
            <td>
                Workshop registration
            </td>
        </tr>
        <tr>
            <td class="time">09:30 - 12:30</td>
            <td>
                <span class="highlight">Morning workshops (two in parallel)</span>
                <div class="location">
                    <a href="/workshops/#app-studies-workshop">App Studies Workshop</a><br>
                    <a href="/workshops/#the-body-as-evidence-humanities-led-approaches-to-computational-analysis-of-embodied-traces">The Body as Evidence</a><br>
                    Refreshments 10:30 - 11:00: The Drum
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">12:30 - 13:30</td>
            <td>
                Lunch (all workshop participants)
                <div class="location">
                    The Market
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">13:30 - 16:30</td>
            <td>
                <span class="highlight">Afternoon workshops (two in parallel)</span>
                <div class="location">
                    <a href="/workshops/#code-checks-workshop">Code Checks Workshop</a><br>
                    <a href="/workshops/#envisioning-print">Envisioning Print</a><br>
                    <strong>Workshop team:</strong> Guyda Armstrong, Giles Bergel, Ian Gifford, Kathryn Hempstead, Tom Higgins, Caroline Jay, Christopher Wilson, and Crystal Wu<br>
                    Refreshments 15:00 - 15:30: The Drum
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">16:30</td>
            <td>
                Informal networking gathering (drinks self-funded)
            </td>
        </tr>
    </table>
    <p>Each workshop costs £40 and is booked separately from the main conference. See the <a href="/workshops/">Workshops page</a> for descriptions and the <a href="/registration/">Registration page</a> for booking.</p>
    </section>
  <!-- WED -->
    <section id="wednesday" class="tab-panel" alt="tab showing the schedule for wednesday">
    <h2 id="overview-wed" alt="Overview of Wednesday" style="font-weight:bold;">Wednesday, 6 January 2027 (Day 1)</h2>
    <table class="schedule-table">
        <tr>
            <td class="time">08:30 - 09:00</td>
            <td>
                Registration
            </td>
        </tr>
        <tr>
            <td class="time">09:00 - 09:30</td>
            <td>
                <span class="highlight">Welcome and opening</span>
            </td>
        </tr>
        <tr>
            <td class="time">09:30 - 10:30</td>
            <td>
                <span class="highlight"><a href="/keynotes/">Keynote</a></span>
            </td>
        </tr>
        <tr>
            <td class="time">10:30 - 11:00</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">11:00 - 12:30</td>
            <td>
                <span class="highlight"><a href="#session1A">Session 1A: Screen Cultures: Film, Television and Visual Archives</a> / <a href="#session1B">Session 1B: LLMs in the Annotation Loop</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">12:30 - 13:30</td>
            <td>
                Lunch
            </td>
        </tr>
        <tr>
            <td class="time">13:30 - 15:00</td>
            <td>
                <span class="highlight"><a href="#session2A">Session 2A: Print Visual Culture: Adverts, Covers, Comics and Catalogues</a> / <a href="#session2B">Session 2B: Reading the Page: Automatic Text Recognition</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">15:00 - 15:30</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">15:30 - 17:00</td>
            <td>
                <span class="highlight"><a href="#session3A">Session 3A: Form and Style: Metre, Voice and Stylometry</a> / <a href="#session3B">Session 3B: From Archives to Data: Records, Tables and Entities</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">17:00 - 19:00</td>
            <td>
                Welcome reception
            </td>
        </tr>
    </table>


<!-- detailed overview -->
<h3 style="font-weight:bold; font-size:2.3em;">Detailed View</h3>
<!-- session heading -->
<h2 id="session1" style="font-weight:bold; font-size:1.8em;">Session 1</h2>
<!-- Session 1A -->
<div class="session-block session-a">
<h3 id="session1A" alt="Session 1A: Screen Cultures: Film, Television and Visual Archives (11:00-12:30)">Session 1A: Screen Cultures: Film, Television and Visual Archives (11:00-12:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/1qSdmDiMkqLW" target="_blank" rel="noopener noreferrer">Every Shot, Zero-Shot: The Decoupling of Framing and Duration in Sound-Era Hollywood and Prestige Film</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Taylor Arnold and Lauren Tilton</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Fc3kGtCVzMDb" target="_blank" rel="noopener noreferrer">Poses and Movement as Visual Manifestations of Political Change in Soviet Newsreels, 1980 to 1990</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Peter Broadwell and Mila Oiva</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Lo6bsoqSEVbY" target="_blank" rel="noopener noreferrer">Staging War in the Deutsche Wochenschau (1940–1945): A Computational Analysis of Cinematic Techniques and the Visual Representation of Soldiers</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Melanie Urban, Elisa Gilbert, Nicolas Ruth, Andreas Niekler and Manuel Burghardt</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/rMfdsMKfRqXm" target="_blank" rel="noopener noreferrer">A Jagged Cut: Reading Visual Archives at Multiple Resolutions with HDBSCAN</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Thomas Smits</span></p>
</div>
<!-- Session 1B -->
<div class="session-block session-b">
<h3 id="session1B" alt="Session 1B: LLMs in the Annotation Loop (11:00-12:30)">Session 1B: LLMs in the Annotation Loop (11:00-12:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/KApnHC3wEUhG" target="_blank" rel="noopener noreferrer">Designing an Auditable LLM-Supported Workflow for Qualitative Thematic Analysis</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Nadia Jul Jeldtoft and Tariq Yousef</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/iJu32Ubg16WP" target="_blank" rel="noopener noreferrer">Leveraging Creative-Process Theories to Enrich a Corpus of Artists' Letters through Annotation Schemes</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Yang Chen and Mark R. H. Gotham</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XVJjG9Ee9lMO" target="_blank" rel="noopener noreferrer">Listening at Scale. Word Embeddings as Historical Domain Knowledge for LLM-assisted Annotation in a Large Corpus of Police Records (Antwerp, 1876-1939)</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Lith Lefranc</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/eXRL9K6VnJvy" target="_blank" rel="noopener noreferrer">Large Language Models in Historical Studies: From Short Answer Scoring to Subject Indexing</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Georg Hofmann, Andreas Hartmann, Fabio Mariani and Annemarie Friedrich</span></p>
</div>
<!-- session heading -->
<h2 id="session2" style="font-weight:bold; font-size:1.8em;">Session 2</h2>
<!-- Session 2A -->
<div class="session-block session-a">
<h3 id="session2A" alt="Session 2A: Print Visual Culture: Adverts, Covers, Comics and Catalogues (13:30-15:00)">Session 2A: Print Visual Culture: Adverts, Covers, Comics and Catalogues (13:30-15:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/P807NvIOEgZp" target="_blank" rel="noopener noreferrer">"Better Things for Better Living": The Evolution of Magazine Advertising Over the 20th Century</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Lavinia Dunagan and Dallas Card</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/w9inr3rGrEXr" target="_blank" rel="noopener noreferrer">Judging a Cover by its Book</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Axel Bax, Sanghoon Oh, Rebecca M. M. Hicke, Matthew Wilkens and David Mimno</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/ez71mWdnrJ4w" target="_blank" rel="noopener noreferrer">Beyond Empty Space: Quantifying Liubai in Chinese Comics (Lianhuanhua) of 20th-Century Chinese Setting</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Aijia Zhang</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/SZJF2lWxkF9B" target="_blank" rel="noopener noreferrer">Private Rooms, Shared Routes: Graph Analysis of 4,898 American Catalog-House Plans, 1907–1960</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Qile Jiang</span></p>
</div>
<!-- Session 2B -->
<div class="session-block session-b">
<h3 id="session2B" alt="Session 2B: Reading the Page: Automatic Text Recognition (13:30-15:00)">Session 2B: Reading the Page: Automatic Text Recognition (13:30-15:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/JVUIOjzAwtJw" target="_blank" rel="noopener noreferrer">A Free Lunch? Adapting PP-OCRv6 for Historical Text Recognition</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Benjamin Kiessling</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Ulhp5Xm8PTa2" target="_blank" rel="noopener noreferrer">From Prompting to Adaptation: Resource-Aware HTR with MLLMs</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Jannis Klähn and Manuel Burghardt</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/o8DwLMWnlzot" target="_blank" rel="noopener noreferrer">Not flawless, but good enough: Vision-language models and the invisible errors of machine transcription</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Wouter Haverals and Andrew Janco</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/270V3z14ORKB" target="_blank" rel="noopener noreferrer">The Archive Is Not the Transcript: A Historian-Centered Evaluation of Automated Text Recognition</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Suphan Kirmizialtin, Leyanah Appadoo, Zeina Khadem and Daisy Guo</span></p>
</div>
<!-- session heading -->
<h2 id="session3" style="font-weight:bold; font-size:1.8em;">Session 3</h2>
<!-- Session 3A -->
<div class="session-block session-a">
<h3 id="session3A" alt="Session 3A: Form and Style: Metre, Voice and Stylometry (15:30-17:00)">Session 3A: Form and Style: Metre, Voice and Stylometry (15:30-17:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/s5Ri1zwlJCG0" target="_blank" rel="noopener noreferrer">Robust Rhymes or Stable Stresses? Testing Stability and Discriminativeness of Stylometric Features</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Théo Moins, Damien Conceicao, Mathias Garnier, Valentina Modolo, Cecile Vermaas and Jean-Baptiste Camps</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/0CyXIlu1ps1h" target="_blank" rel="noopener noreferrer">Merten’s Metre: The (Non)sense of Rhythm of a Medieval Scribe</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Sofie Moors and Wouter Haverals</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/QZ19Pcwgnz4i" target="_blank" rel="noopener noreferrer">Child Voice, Idiolect, and Characterization in Twain’s Fiction</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Manal Altammami</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/J49yzp5Zqwqh" target="_blank" rel="noopener noreferrer">Intrinsic Dimension of Texts</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Kumiko Tanaka-Ishii</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/DCZfywQ5nkCt" target="_blank" rel="noopener noreferrer">Keeping it in Shape: Semantic Transpositions of a Form-Bound Text</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Manuela Marchesini and Stefano Franchi</span></p>
</div>
<!-- Session 3B -->
<div class="session-block session-b">
<h3 id="session3B" alt="Session 3B: From Archives to Data: Records, Tables and Entities (15:30-17:00)">Session 3B: From Archives to Data: Records, Tables and Entities (15:30-17:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/DlKAtFgYBkMj" target="_blank" rel="noopener noreferrer">Computer-Assisted Layout and Table Recognition in Handwritten Meteorological Records</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Constantin Lehenmeier and Manuel Burghardt</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/QqnXDLaml7ZM" target="_blank" rel="noopener noreferrer">Analysing Migration Applications – Tracing the Administrative Process in a Stream of Digitised Pages</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Marijn Koolen, Yeqian Li, Rik Hoekstra and Marijke van Faassen</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/sxEbHQPMBflV" target="_blank" rel="noopener noreferrer">An Exploration of long-tail Named Entity Recognition and Linking for the Study of 19th Century Opium Trade</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Yijia Izzie He, Sander Molenaar and Marieke van Erp</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/ca4IP4AJ6zYi" target="_blank" rel="noopener noreferrer">Agréez, Monsieur, mes entités les plus distinguées: Measuring Human Labour for NER Post-Correction</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Tess Dejaeghere, Julie Birkholz and Fien Messens</span></p>
</div>
    </section>
  <!-- THU -->
    <section id="thursday" class="tab-panel" alt="tab showing the schedule for thursday">
    <h2 id="overview-thu" alt="Overview of Thursday" style="font-weight:bold;">Thursday, 7 January 2027 (Day 2)</h2>
    <table class="schedule-table">
        <tr>
            <td class="time">08:30 - 09:00</td>
            <td>
                Arrival
            </td>
        </tr>
        <tr>
            <td class="time">09:00 - 10:30</td>
            <td>
                <span class="highlight"><a href="#lightningtalks">Lightning talks</a></span>
            </td>
        </tr>
        <tr>
            <td class="time">10:30 - 11:00</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">11:00 - 12:30</td>
            <td>
                <span class="highlight"><a href="#session4A">Session 4A: Visual Collections at Scale: Retrieval, Matching and Motif Analysis</a> / <a href="#session4B">Session 4B: Computational Philology and Digital Editions</a> / <a href="#session4C">Session 4C: Inner Lives: Mind, Body and Emotion in Narrative</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">12:30 - 13:30</td>
            <td>
                Lunch
            </td>
        </tr>
        <tr>
            <td class="time">13:30 - 15:00</td>
            <td>
                <span class="highlight"><a href="#session5A">Session 5A: Manuscripts: Hands, Layouts and Lineages</a> / <a href="#session5B">Session 5B: Critical Methods: Inference, Uncertainty and Visualisation</a> / <a href="#session5C">Session 5C: Space, Place and Environment in Fiction</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">15:00 - 15:30</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">15:30 - 17:00</td>
            <td>
                <span class="highlight"><a href="#session6A">Session 6A: Theatre, Drama and Performance</a> / <a href="#session6B">Session 6B: Knowledge Graphs, Provenance and Contested Pasts</a> / <a href="#session6C">Session 6C: Gender, Desire and Fan Cultures</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">17:00 - 18:00</td>
            <td>
                <span class="highlight"><a href="#postersession">Poster session</a></span>
            </td>
        </tr>
        <tr>
            <td class="time">Evening</td>
            <td>
                <a href="/social_events/">Optional group dinners</a>
                <div class="location">
                    The local organisers will email registered attendees with further details.
                </div>
            </td>
        </tr>
    </table>


<!-- detailed overview -->
<h3 style="font-weight:bold; font-size:2.3em;">Detailed View</h3>
<!-- Lightning talks -->
<h2 style="font-weight:bold; font-size:1.8em;">Lightning Talks</h2>
<div class="session-block alt-session">
<h3 id="lightningtalks" alt="Lightning Talks (09:00-10:30)">Lightning Talks (09:00-10:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>
<p class="paper-entry"><span class="paper-title">Data in context: Arvest 2.0, a multimodal environment between close and distant reading</span><br><span class="paper-authors">Jacob Hart, Erell Choulette and Clarisse Bardiot</span></p>
<p class="paper-entry"><span class="paper-title">Software Engineer</span><br><span class="paper-authors">Korede Aderele</span></p>
<p class="paper-entry"><span class="paper-title">Vox Lapidum: AI-Assisted Inquiry in Roman Epigraphy</span><br><span class="paper-authors">Federico Di Pasqua, Phillip Benjamin Ströbel, Anne Kolb, Jens Bartels, Johannes Graen, Ursula Stohler, Marcial Koch and Charlotte Axelsson</span></p>
<p class="paper-entry"><span class="paper-title">Less is More? What Fragmentology can do to Mitigate Survivorship Bias in German- and Dutch- language Medieval Manuscripts</span><br><span class="paper-authors">Sofie Moors</span></p>
<p class="paper-entry"><span class="paper-title">Building an Enriched Corpus of Low Countries Pamphlets to Detect Early Modern Echo Chambers (1550–1850)</span><br><span class="paper-authors">Alie Lassche</span></p>
<p class="paper-entry"><span class="paper-title">Surfacing Mutual Aid in the Founders Online</span><br><span class="paper-authors">Shuyang Yu, Sandeep Soni, Andrew Davenport and Lauren Klein</span></p>
<p class="paper-entry"><span class="paper-title">LLM-based Relation Extraction from Biographical Texts: Preliminary Experiments on the Austrian Biographical Dictionary (ÖBL)</span><br><span class="paper-authors">Marija Đokić Petrović, Matthias Schlögl, Max Beck and Elisabeth Eder</span></p>
<p class="paper-entry"><span class="paper-title">Dilution Maps: A Computational Cartography of Political Fields in Early Modern Empires</span><br><span class="paper-authors">Luca Scholz</span></p>
<p class="paper-entry"><span class="paper-title">Archival Map Sheets as Urban Electricity Networks</span><br><span class="paper-authors">Doruk Sen</span></p>
<p class="paper-entry"><span class="paper-title">Where Was "the West"? A Reproducible Pipeline for Tracking Geographic Concepts in Presidential Rhetoric</span><br><span class="paper-authors">Cecily Zander</span></p>
<p class="paper-entry"><span class="paper-title">WaST a statistical view on the Wave Model in linguistics</span><br><span class="paper-authors">Grégoire Clarté</span></p>
<p class="paper-entry"><span class="paper-title">Semantic Repatriation: Measuring Colonial Meaning Loss in Multilingual AI through Algerian Cultural Concepts</span><br><span class="paper-authors">Elhadj Moussa Benmoussa</span></p>
<p class="paper-entry"><span class="paper-title">Who Gets to Speak in AI News? A Pilot Study of Gendered Source Representation</span><br><span class="paper-authors">Minghui Zhao</span></p>
<p class="paper-entry"><span class="paper-title">The Heftroman Corpus: 437 Million Tokens of German Popular Fiction in Derived Text Format</span><br><span class="paper-authors">Leonard Konle, Leinen Peter, Keli Du, Philippe Genêt, Fotis Jannidis, Christof Schöch and Leander Seige</span></p>
<p class="paper-entry"><span class="paper-title">Semantic Upconversion of EPUBS: Text Type Classification with Open-Weight LLMs</span><br><span class="paper-authors">Marina Spielberg, Leonard Konle and Fotis Jannidis</span></p>
<p class="paper-entry"><span class="paper-title">Emotional Structure of 20th-Century Russian Short Prose: A Comparison of Lexical and Reader-Perceived Affective Profiles</span><br><span class="paper-authors">Margarita A. Kirina</span></p>
<p class="paper-entry"><span class="paper-title">Reading the Reader: A Mixed-Methods Approach to Reader Engagement in Chinese Web Novels</span><br><span class="paper-authors">Ze Yu and Yuerong Hu</span></p>
<p class="paper-entry"><span class="paper-title">Evaluating Computer Vision Models on Long-Form Webtoon Images</span><br><span class="paper-authors">Xiaoyu Zhou, Federico Pianzola and Janina Wildfeuer</span></p>
<p class="paper-entry"><span class="paper-title">Theory at Scale: Testing Ensembles of Interpretive Variables across Ten Thousand TikTok Videos</span><br><span class="paper-authors">Andres Karjus and Sander Paekivi</span></p>
</div>
<!-- session heading -->
<h2 id="session4" style="font-weight:bold; font-size:1.8em;">Session 4</h2>
<!-- Session 4A -->
<div class="session-block session-a">
<h3 id="session4A" alt="Session 4A: Visual Collections at Scale: Retrieval, Matching and Motif Analysis (11:00-12:30)">Session 4A: Visual Collections at Scale: Retrieval, Matching and Motif Analysis (11:00-12:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Tju00L5OBZYD" target="_blank" rel="noopener noreferrer">Composed Image Retrieval for Cultural Heritage Collections through Query Reformulation with Generative Multimodal Large Language Models</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Fan Xu, Yahanaa Mathansingh and Luis A. Leiva</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/fbQTrnHLlhVJ" target="_blank" rel="noopener noreferrer">Contrastive fragment matching on Ancient Greek Vases</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Márton Berettyán, Nora Balogh, Marta Kipke and Tariq Yousef</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XHmMmhAOLeNI" target="_blank" rel="noopener noreferrer">Viral Images: Identifying Reprintings within 1.5 Million Newspaper Photographs in Chronicling America</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Bruno Buccalon, Yueran Sun and Benjamin Lee</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/mEk4F2qUDzt9" target="_blank" rel="noopener noreferrer">Under the Canopy: A Methodological Comparison for Computational Motif Analysis in Nineteenth-Century Painting</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Rie Eriksen, Marta Kipke, Katrine Baunvig and Kristoffer Nielbo</span></p>
</div>
<!-- Session 4B -->
<div class="session-block session-b">
<h3 id="session4B" alt="Session 4B: Computational Philology and Digital Editions (11:00-12:30)">Session 4B: Computational Philology and Digital Editions (11:00-12:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/PVOhTwfS3nzJ" target="_blank" rel="noopener noreferrer">From Printed Critical Apparatus to Structured Data: A Case Study on the Benedictine Vulgate</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Sophie Robert-Hayek and Siying Chen</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/u7BLnWQyBlE1" target="_blank" rel="noopener noreferrer">Adapting Small Language Models for Schema-Constrained TEI Document Encoding</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Nicolas Angleraud, Juliette Janès, Lucence Ing, Antonia Karamolegkou, Maïna Laurent, Benoît Sagot and Thibault Clérice</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/YD2NCgxA6Dwl" target="_blank" rel="noopener noreferrer">Alexander and Alexandri: Diplomatic Entity Clustering in the Old Icelandic Alexanders Saga</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Pontus Henningsson, Alexandra Petrulevich and Eva Pettersson</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Behnz4PirjEK" target="_blank" rel="noopener noreferrer">TIRESIAS: Tokenizer-free Infilling over Recomposed Encodings with Span-level Interleaved Attention Stacks</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Jacob Murel, William Zhao and Barbara Graziosi</span></p>
</div>
<!-- Session 4C -->
<div class="session-block session-c">
<h3 id="session4C" alt="Session 4C: Inner Lives: Mind, Body and Emotion in Narrative (11:00-12:30)">Session 4C: Inner Lives: Mind, Body and Emotion in Narrative (11:00-12:30)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/E2mXgPdjFFYa" target="_blank" rel="noopener noreferrer">Measuring Interiority: Representations of Inner Life in Fiction at Scale</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Chelsea Chen, Michelle Lin and David Bamman</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/4ikDKeUIzbFJ" target="_blank" rel="noopener noreferrer">When does a Text Depict Mental States? Automating a Span Labeling Task using LLMs.</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Jeanne Bollée and Thierry Poibeau</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XVJh2CiRs32v" target="_blank" rel="noopener noreferrer">Modelling Embodiment in Narratives</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Katrin Rohrbacher, Janno Reincke and Michaela Mahlberg</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/N3Qy5RsXhuyl" target="_blank" rel="noopener noreferrer">(Don't) Judge a Text by Its Segments: How Segmentation Affects the Correlation Between Emotion and Event in Literary Texts</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Jana Lüdtke, Anne Heumann, Evelyn Gius, Gerhard Lauer, Chris Biemann, Hans Ole Hatzel and Haimo Stiemer</span></p>
</div>
<!-- session heading -->
<h2 id="session5" style="font-weight:bold; font-size:1.8em;">Session 5</h2>
<!-- Session 5A -->
<div class="session-block session-a">
<h3 id="session5A" alt="Session 5A: Manuscripts: Hands, Layouts and Lineages (13:30-15:00)">Session 5A: Manuscripts: Hands, Layouts and Lineages (13:30-15:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/HcveDdqoD51g" target="_blank" rel="noopener noreferrer">The Little Hands of Antwerp. Unsupervised Writer Identification in a Visual Corpus of Vernacular Aldermen Deeds (ca. 1300-1350)</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Mike Kestemont, Jan Burgers, Bram Caers, Godfried Croenen, Els De Paermentier, Jeroen Deploige, Gernot A. Fink, Tim Raven, Remco Sleiderink, Caroline Vandyck, Malamatenia Vlachou Efstathiou, Georg Vogeler and Robin Waeytens</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/bQRQDYnfA1WB" target="_blank" rel="noopener noreferrer">The Dataset of Joins (DJ): A Validated Benchmark for the Computational Rejoining of Cairo Genizah Fragments</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Gal Grudka-Juster, Sharva Gogawale, Omer Ventura, Iddo Hakim, Avichai Levy, Berat Kurar-Barakat, Daria Vasyutinsky-Shapira, Daniel Stökl Ben Ezra, Judith Olszowy-Schlanger, Avi Shmidman and Nachum Dershowitz</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XaJDiNW61OgO" target="_blank" rel="noopener noreferrer">Quantifying Visual Complexity of Late Medieval Manuscript Page Layouts</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Gleb Schmidt, Daria Korop, Jan Hajič, Martin Roček, Elena Šikudová and Lucie Doležalová</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/AX4pd6wLK7hD" target="_blank" rel="noopener noreferrer">Evaluating computational phylogenetics for textual transmission: a study based on simulated and empirical data</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Jean-Baptiste Camps, Ulysse Godreau and Benedetta Salvati</span></p>
</div>
<!-- Session 5B -->
<div class="session-block session-b">
<h3 id="session5B" alt="Session 5B: Critical Methods: Inference, Uncertainty and Visualisation (13:30-15:00)">Session 5B: Critical Methods: Inference, Uncertainty and Visualisation (13:30-15:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/wCVmIRADK9Oc" target="_blank" rel="noopener noreferrer">Same Data, Different Inferences? What Frequentist and Bayesian Paradigms Change in Humanities Data Analysis</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Rabea Kleymann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/8c4P3hrBOccc" target="_blank" rel="noopener noreferrer">From Punctual Classification to Distant Doubt: Mapping Uncertain Outcomes in ECtHR Predictions</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Bokar N'Diaye, Chloe Papadopoulou, Orsola Borrini and Tobias Blanke</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/SivHTSqJa3B8" target="_blank" rel="noopener noreferrer">From Embeddings to Semantic Maps: UMAP as a Heuristic Tool for Critical Exploration in the Humanities</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Martin Grandjean and Arthur Michelet</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/JHddObHIwmVe" target="_blank" rel="noopener noreferrer">AI Ethics: Analysing the Field</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Brian Ball, Alex Cline, David Freeborn, Alice Helliwell, Todd Linkner, Zhuoqui Liu, Kevin Loi-Heng, Rafael Morris and Sean Rogers</span></p>
</div>
<!-- Session 5C -->
<div class="session-block session-c">
<h3 id="session5C" alt="Session 5C: Space, Place and Environment in Fiction (13:30-15:00)">Session 5C: Space, Place and Environment in Fiction (13:30-15:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/NgupryGgLMhh" target="_blank" rel="noopener noreferrer">Finding Setting: Operationalizating a basic Narratological Category for Computational Literary Studies and Applying it to German Language Literature of the 19th Century</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Daniel Kababgi and Berenike Herrmann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/ltr4ZltRYMkb" target="_blank" rel="noopener noreferrer">“Laying out the subject before the eyes”? Measuring Sensory Information and Imageability in Literary Spatial Descriptions</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Emilie Sitter and Berenike Herrmann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/BaOEmmgNAJUE" target="_blank" rel="noopener noreferrer">Manner, Not Magnitude: Distance Does Not Predict How Fiction Frames a Journey</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Sandeep Soni and Louise Zhu</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/wktCZJuWp14H" target="_blank" rel="noopener noreferrer">From Environmental Keywords to Candidate Tropes: A Relational Pipeline for Computational Literary Analysis</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Giulia Grisot</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/aQq5SQnKJdS2" target="_blank" rel="noopener noreferrer">Material Agency as Literary Verb Semantics</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Thomas Haider</span></p>
</div>
<!-- session heading -->
<h2 id="session6" style="font-weight:bold; font-size:1.8em;">Session 6</h2>
<!-- Session 6A -->
<div class="session-block session-a">
<h3 id="session6A" alt="Session 6A: Theatre, Drama and Performance (15:30-17:00)">Session 6A: Theatre, Drama and Performance (15:30-17:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/SM9ujoO2WXRY" target="_blank" rel="noopener noreferrer">Friends on the Page, Neighbours on the Stage: GNN Models for GerDraCor Relation Types</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Anna Moskvina</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/16dgQ0g8drkB" target="_blank" rel="noopener noreferrer">Automatic Annotation of Translation Phenomena in Arabic Shakespeare</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Tariq Yousef, Fatima Al-Abdullah and Eid Mohamed</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/hO5VQb1T7RzA" target="_blank" rel="noopener noreferrer">Small corpus, many doubts. Measuring uncertainty in heritage computer vision</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Marion Charpier, Fantin Le Ber, Lauren Launay and Emmanuelle Bermès</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/YWXwuDEaHtgs" target="_blank" rel="noopener noreferrer">Performing Arts Photographs as Evidence of Staging Practices</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Giacomo Alliata and Clarisse Bardiot</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/l9Vv2M8SBux7" target="_blank" rel="noopener noreferrer">The Shortcom Is Not a Short Sitcom: Visual and Aural Pacing in French Television Comedy</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Taylor Arnold</span></p>
</div>
<!-- Session 6B -->
<div class="session-block session-b">
<h3 id="session6B" alt="Session 6B: Knowledge Graphs, Provenance and Contested Pasts (15:30-17:00)">Session 6B: Knowledge Graphs, Provenance and Contested Pasts (15:30-17:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/skIuCvb1zCqk" target="_blank" rel="noopener noreferrer">From Argument Mining to Knowledge Graph to Graph-RAG: Re-constructing Post-Disaster Discourse in Historical Newspapers</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Sarah Oberbichler and Venkat Sai Snehith Raja</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/QSCaebRxKea7" target="_blank" rel="noopener noreferrer">From Listening to Heritage: Analysing Visitor Questionnaires on Radio Luxembourg with a Reusable Ontology and Knowledge Graph</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Dominique Santana, Mehrdad Almasi and Florence Yang Fuhui Brekelmans</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/WBZ86mGgoFWl" target="_blank" rel="noopener noreferrer">Auditing Apparatus Preservation in Contested-Knowledge Retrieval: A Typed-Contestation Layer over the Factoid Model and a Coverage Metric</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Ricardo Ledan</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/CtU0Kq39mFpX" target="_blank" rel="noopener noreferrer">Colonial Extractions: A Computational Provenance Analysis of the British Museum's African Collection</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Louis Merriam</span></p>
</div>
<!-- Session 6C -->
<div class="session-block session-c">
<h3 id="session6C" alt="Session 6C: Gender, Desire and Fan Cultures (15:30-17:00)">Session 6C: Gender, Desire and Fan Cultures (15:30-17:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/I5P1fxFlQzap" target="_blank" rel="noopener noreferrer">Measuring Gender Representation in Animated Films</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">David Bamman, Allison Cooper, Reina Kushihashi, Madison Mar and Ruby Alvarez Rubio</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/FivEvSuOFafp" target="_blank" rel="noopener noreferrer">Making Lesbian Desire Legible: Authorial Position, Narrative Sanction, and Intimate Relations in Belle Époque French Fiction</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Violette Saïag, Aurélien Pellet, Nicolas Baumard, Marie Puren and Florian Cafiero</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/yeaalGGLxyW5" target="_blank" rel="noopener noreferrer">He Smirked Smirkingly: Gender in Straight and "Boys' Love" Romance Webnovels</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Kiara Liu and Matthew Wilkens</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/823EWzisvEdS" target="_blank" rel="noopener noreferrer">Do Fandoms Have a Voice? Tracing Stylistic Conventions across Fan Communities and Genre Norms</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Marc Barcelos and Mia Jacobsen</span></p>
</div>
<!-- Poster session -->
<h2 style="font-weight:bold; font-size:1.8em;">Poster Session</h2>
<div class="session-block alt-session">
<h3 id="postersession" alt="Poster Session (17:00-18:00)">Poster Session (17:00-18:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Location: TBA</span></div>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Cy4In3my5NKT" target="_blank" rel="noopener noreferrer">A Bayesian Approach to Modality and Regionality in Medieval Chant</a></span><br><span class="paper-authors">Tim Eipert, Christoph Finkensiep and Fabian C. Moss</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/7b7ZDHAcx0eB" target="_blank" rel="noopener noreferrer">De-idolization: Computational Evidence for a Multimodal Aesthetic Shift in Taiwanese Popular Music, 1990–2025</a></span><br><span class="paper-authors">Shuo Wang</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/bdsqNTwkNlBi" target="_blank" rel="noopener noreferrer">KERNEL: KERNEL Exists to Recognize Nucleus in Eclectic Lyrics</a></span><br><span class="paper-authors">Marceau Hernandez, Gaël Lejeune and Karine Abiven</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/jw5D3L8yfOqS" target="_blank" rel="noopener noreferrer">What Are True Crime Podcasts Anyway? Applying Biber’s Multidimensional Analysis to Podcast Transcripts</a></span><br><span class="paper-authors">Loren Verreyen and Mike Kestemont</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XsfiQFEz3k3h" target="_blank" rel="noopener noreferrer">Automatic Iconographic Annotation of Medieval Illuminations: Comparing Generative Vision–Language Models and Supervised Discriminative Classifiers</a></span><br><span class="paper-authors">Vincent Jolivet, Lucas Terriel and Chahan Vidal-Gorène</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/AdhE51DiLQbu" target="_blank" rel="noopener noreferrer">Text Says Girls, Images Say Boys: The Representation Gap in French Children's Literature (1833–1943) / A Joint Computational Analysis of Text and Illustration</a></span><br><span class="paper-authors">Denise Atzori and Thierry Poibeau</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/VpUFgGSfvWEJ" target="_blank" rel="noopener noreferrer">A Few Good Charters: What the Scribes Left Unmarked — Gold, Silver, and Transfer in the Structural Segmentation of Medieval Charters</a></span><br><span class="paper-authors">Tamas Kovacs, Anguelos Nicolaou, Johannes Laroche and Georg Vogeler</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Iq4nIdnyubiu" target="_blank" rel="noopener noreferrer">Woruldende: Eschatological Vocabulary in Old English Homilies</a></span><br><span class="paper-authors">Katrin Levy, Shai Gordin and Eliese-Sophia Lincke</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/aNbHz8HzHJ2m" target="_blank" rel="noopener noreferrer">The (almost) invisible poet: How Vergilian is Ausonius’ Cento Nuptialis?</a></span><br><span class="paper-authors">Ben Nagy and Thibault Clérice</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/dOiHTouz9H9X" target="_blank" rel="noopener noreferrer">Attested, Not Exhaustive: Constructing and Evaluating Benchmarks for Literary Intertextuality Detection</a></span><br><span class="paper-authors">Maria Levchenko</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/veSIY3SEZv5d" target="_blank" rel="noopener noreferrer">The “Material Spectrum” of Literary Characters: Modelling Garment and Dietary Relations in Dream of the Red Chamber</a></span><br><span class="paper-authors">Maolin Chen and Chunyu Kit</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/SIhmmG833jGW" target="_blank" rel="noopener noreferrer">Characters’ Emotions. A study on direct, indirect and reflective descriptions of emotions in Early Modern English Dramatic Literature</a></span><br><span class="paper-authors">Gretel Goh and Joy Pang</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/NHMzmgq1fNbQ" target="_blank" rel="noopener noreferrer">A Multilingual Dataset and Classifier for Narrative Events</a></span><br><span class="paper-authors">Noa Visser Solissa, Zitta Arlivia, Emma Dolci, Benedetta Ferrian, Hurrotul Firdausiyah, Andreas van Cranenburgh and Federico Pianzola</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/su0ml724PcPj" target="_blank" rel="noopener noreferrer">Reflecting on the Hermeneutical Potential of Form-Based Vectors: First Experiments</a></span><br><span class="paper-authors">Luca Giovannini</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/GKhsA3TVtGZn" target="_blank" rel="noopener noreferrer">Finding Poems in the Princeton Prosody Archive</a></span><br><span class="paper-authors">Rebecca Sutton Koeser, Laure Thompson and Meredith Martin</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/FHH0UPH529DB" target="_blank" rel="noopener noreferrer">The Standardization of Fast Fiction: Methods and Preliminary Results</a></span><br><span class="paper-authors">Dennis Yi Tenen, Yingyi Shu and Narrative Intelligence Lab</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/yEZTfVl39CQv" target="_blank" rel="noopener noreferrer">Frihed Changes Company: Selective Lexical Reorganization in Danish Fiction, 1870–1899</a></span><br><span class="paper-authors">Yuri Bizzoni</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Kpj5vG9IDQ40" target="_blank" rel="noopener noreferrer">Genre-Specific Language Change in Danish Newspapers, 1666–1849</a></span><br><span class="paper-authors">Pascale Feldkamp, Rie Schmidt Eriksen, Kit Morgenstjerne Ørskov, Yuri Bizzoni and Kristoffer Laigaard Nielbo</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/sRBlvxG3ztbE" target="_blank" rel="noopener noreferrer">The Speed of Reform Adoption: A Computational Study of 20th-century Norwegian Newspapers</a></span><br><span class="paper-authors">Amélie Quilichini, David Nabergoj, Antoine Doucet and Marko Robnik Šikonja</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/I9sQys5rG5dH" target="_blank" rel="noopener noreferrer">Changes in the Coverage of East Asians in Historical American Print Media</a></span><br><span class="paper-authors">Samir Rangwalla and Shijia Liu</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/tLZGdi4wNdXR" target="_blank" rel="noopener noreferrer">Can Silence be Annotated? Auditing an Absence-Based Category in LLM Annotation of Le Gaulois (1905–1906)</a></span><br><span class="paper-authors">Ferdaous Affan</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/x6bNlDAMz6eI" target="_blank" rel="noopener noreferrer">Building Authority: Citation as a Strategy of Public Intellectual Legitimation in Italian Women’s Conferences, 1870–1936</a></span><br><span class="paper-authors">Daniela Vitagliano</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/iqoewQcw9dAj" target="_blank" rel="noopener noreferrer">More Context, More Data, or Larger Models? Lessons Learned from Classifying Life Stages in 18th Century Biographies</a></span><br><span class="paper-authors">Patrick Daniel Brookshire</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/1Dfmc44vYjMK" target="_blank" rel="noopener noreferrer">Comparative Analysis of Family Structure in Historical Social Networks</a></span><br><span class="paper-authors">Peter Qi Zhan, Jasmin Bettstein and Tara Lee Andrews</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/aA4Wb3heseO8" target="_blank" rel="noopener noreferrer">Compositional measures of linguistic diversity - adapting Jensen-Shannon Distance and Earth Mover’s Distance to a digital linguistic context</a></span><br><span class="paper-authors">Hannes Essfors</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/3r5T102xe9AB" target="_blank" rel="noopener noreferrer">Measuring linguistic diversity in Canada, 1991-2021 - A panel data analysis on provinces and territories</a></span><br><span class="paper-authors">Juliane Benson</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/cV70DxL8zs83" target="_blank" rel="noopener noreferrer">The seed-word conundrum: there is no such thing as too much contemporary influence for inferring historical emotion semantics of words</a></span><br><span class="paper-authors">Jona Hassenbach and Andreas Baumann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/4UveaGAH44Xt" target="_blank" rel="noopener noreferrer">Chronosensitive Representation as a Missing Dimension of Language Model Evaluation</a></span><br><span class="paper-authors">Noah Kim-Baumann and Torsten Hiltmann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/saemGib8U87w" target="_blank" rel="noopener noreferrer">Assessing OCR Quality for Morphosyntactic Analysis in a French Corpus: Methodology and Application</a></span><br><span class="paper-authors">Qi Wang, Mélanie Barret, Astrid Chevance and Frédérique Mélanie-Becquet</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/n2myGgV6Nz33" target="_blank" rel="noopener noreferrer">Revisiting the Tea Leaves Test: An LLM-Based Evaluation of Different Topic Modeling Approaches</a></span><br><span class="paper-authors">Andreas Niekler, Lukas Smolny and Manuel Burghardt</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/d1wQ5cO9ktjG" target="_blank" rel="noopener noreferrer">A reproduction of the “Test for Uniformity of P-values”</a></span><br><span class="paper-authors">Keli Du, Christof Schöch and Julia Röttgermann</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/uvY4B15yeqPQ" target="_blank" rel="noopener noreferrer">Grammar on Trial: Forensic Authorship Verification across Twenty-Three Languages and Three Genres</a></span><br><span class="paper-authors">Lukasz Gagala</span></p>
</div>
    </section>
  <!-- FRI -->
    <section id="friday" class="tab-panel" alt="tab showing the schedule for friday">
    <h2 id="overview-fri" alt="Overview of Friday" style="font-weight:bold;">Friday, 8 January 2027 (Day 3)</h2>
    <table class="schedule-table">
        <tr>
            <td class="time">08:30 - 09:00</td>
            <td>
                Arrival
            </td>
        </tr>
        <tr>
            <td class="time">09:00 - 10:00</td>
            <td>
                <span class="highlight"><a href="/keynotes/">Keynote</a></span>
            </td>
        </tr>
        <tr>
            <td class="time">10:00 - 10:30</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">10:30 - 12:00</td>
            <td>
                <span class="highlight"><a href="#session7A">Session 7A: Music Cultures and Computational Musicology</a> / <a href="#session7B">Session 7B: Canons, Publishers and Cultural Fields</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">12:00 - 12:45</td>
            <td>
                Lunch
            </td>
        </tr>
        <tr>
            <td class="time">12:45 - 14:15</td>
            <td>
                <span class="highlight"><a href="#session8A">Session 8A: Language Models and Language Change</a> / <a href="#session8B">Session 8B: Quotation, Speech and Intertextuality</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">14:15 - 14:30</td>
            <td>
                Refreshments
            </td>
        </tr>
        <tr>
            <td class="time">14:30 - 16:00</td>
            <td>
                <span class="highlight"><a href="#session9A">Session 9A: Ancient Scripts and Classical Corpora</a> / <a href="#session9B">Session 9B: Characters and Plot</a></span>
                <div class="location">
                    Rooms TBA
                </div>
            </td>
        </tr>
        <tr>
            <td class="time">16:00 - 17:00</td>
            <td>
                <span class="highlight">Closing plenary, awards, and handover</span>
            </td>
        </tr>
    </table>


<!-- detailed overview -->
<h3 style="font-weight:bold; font-size:2.3em;">Detailed View</h3>
<!-- session heading -->
<h2 id="session7" style="font-weight:bold; font-size:1.8em;">Session 7</h2>
<!-- Session 7A -->
<div class="session-block session-a">
<h3 id="session7A" alt="Session 7A: Music Cultures and Computational Musicology (10:30-12:00)">Session 7A: Music Cultures and Computational Musicology (10:30-12:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/SNNstqjxT8y1" target="_blank" rel="noopener noreferrer">Studying Chord Properties from Audio: A Diachronic Analysis of Root, Bass, and Pitch-Class Content</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Benjamin Henzel, Yiwei Ding, Fabian C. Moss and Christof Weiß</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/T6WL7ugR2a4O" target="_blank" rel="noopener noreferrer">Music I Care About (MusICA-MetaBench): Automated On-Demand Multimodal Music Perception Benchmarking of LLMs</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Tomáš Sourada, Katia Vendrame and Jan Hajič Jr.</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/RNUzWaudVuS6" target="_blank" rel="noopener noreferrer">No Class, No Style? A Stylometric Analysis of Identity and Stylistic Individuation in Dutch Hip-Hop</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Jeroen Kole</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/JxA3LBBHIhb8" target="_blank" rel="noopener noreferrer">When Is a Band a Sinking Ship: A Ship of Theseus Analysis of Membership Replacement and Band Survival</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Edward Abel, Andrew Goddard, Peter Smith and John Hall</span></p>
</div>
<!-- Session 7B -->
<div class="session-block session-b">
<h3 id="session7B" alt="Session 7B: Canons, Publishers and Cultural Fields (10:30-12:00)">Session 7B: Canons, Publishers and Cultural Fields (10:30-12:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/6wkJLYJf5knv" target="_blank" rel="noopener noreferrer">Detecting Printers' Specialties in Early Modern English Books</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">John Ladd</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Cbw8smSEehNR" target="_blank" rel="noopener noreferrer">Counting the Press: How Aggregation Shapes Historical Inference in American Newspaper Directories</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Daniel Evans</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/xa5saotkZnqW" target="_blank" rel="noopener noreferrer">Ageing institutions ossify a cultural field: Evidence from Soviet book publishing for children</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Kirill Maslinsky</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/bW8xpeCiSk3C" target="_blank" rel="noopener noreferrer">Putting the Canon under a Microscope: Canonization Processes in German School Curricula</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Judith Brottrager and Thomas Weitin</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/NTpegGzZIuCi" target="_blank" rel="noopener noreferrer">Shipping the Nation-State: Fandomised Geopolitics and Pairing Networks across Two AO3 Fandoms</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Ruicen Li</span></p>
</div>
<!-- session heading -->
<h2 id="session8" style="font-weight:bold; font-size:1.8em;">Session 8</h2>
<!-- Session 8A -->
<div class="session-block session-a">
<h3 id="session8A" alt="Session 8A: Language Models and Language Change (12:45-14:15)">Session 8A: Language Models and Language Change (12:45-14:15)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/JpB8ZgI0boIZ" target="_blank" rel="noopener noreferrer">What Do Historical Language Models Model (position paper)</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Thierry Poibeau</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/9cBCk8268j2O" target="_blank" rel="noopener noreferrer">The Glitch in the Machine: Re-Reading Historical Language by Interpreting Model Deviation</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Kaspar Beelen, Daniel C. S. Wilson, Ruth Ahnert, Mariona Coll Ardanuy, Nilo Pedrazzini and Paolo Marangio</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/kSzNUUJDl81i" target="_blank" rel="noopener noreferrer">The Evolution of Written Chinese (1910–1945): A Computational Study of Newspapers</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Louis Merriam</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/EXPky7D7Ldgd" target="_blank" rel="noopener noreferrer">On the Relationship Between Perplexity, Ideology, and Sentiment in German Party Manifestos</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Thora Hagen</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/eyvHfWmLZ10O" target="_blank" rel="noopener noreferrer">Do Low-Resource Languages Have a Place of Their Own in Large Language Models? An Empirical Study of Urdu</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Syed Juned Ali</span></p>
</div>
<!-- Session 8B -->
<div class="session-block session-b">
<h3 id="session8B" alt="Session 8B: Quotation, Speech and Intertextuality (12:45-14:15)">Session 8B: Quotation, Speech and Intertextuality (12:45-14:15)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/5aTLuSER1CkW" target="_blank" rel="noopener noreferrer">NightmareDiscourseBench: A Benchmark Dataset for Fictional Direct Discourse Identification Pipelines</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Claudia Carroll, Gabi Kirilloff and Dashiell Leigh</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/drIt0a1m9i8T" target="_blank" rel="noopener noreferrer">Not Every Match Is a Quotation: Evaluating LLMs for Quotation Detection in Literary Reception</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Erik Ketzan and Irina Torde</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/Ytp9Pm2eE60C" target="_blank" rel="noopener noreferrer">Retrieving Biblical Intertextual References in Karen Blixen’s Seven Gothic Tales</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">András Kovács, Alexander Conroy, Daniel Hershcovich and Jens Bjerring-Hansen</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/IpSLWPFedYek" target="_blank" rel="noopener noreferrer">Retrieving Patristic References and Modelling Topics in Bullinger’s Reformation Correspondence</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Lena Pickartz, Philipp Schaer and Phillip B. Ströbel</span></p>
</div>
<!-- session heading -->
<h2 id="session9" style="font-weight:bold; font-size:1.8em;">Session 9</h2>
<!-- Session 9A -->
<div class="session-block session-a">
<h3 id="session9A" alt="Session 9A: Ancient Scripts and Classical Corpora (14:30-16:00)">Session 9A: Ancient Scripts and Classical Corpora (14:30-16:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/J8Ty9k0nvphy" target="_blank" rel="noopener noreferrer">Two Sign-Regimes in the Indus Corpus: Templated Tablets and Marker-Anchored Seals</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Praveen Khanna</span></p>
<p class="paper-entry"><span class="paper-title">The Logogram Density Index: Measuring Logographic Writing in Cuneiform</span> <span class="paper-type">(short)</span><br><span class="paper-authors">Luis Saenz</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/pENmdpi2tvQm" target="_blank" rel="noopener noreferrer">Reopening Plato's Case: Authorship Verification of the Epinomis and Two Disputed Letters</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Matilde Basilicati and Andrea Nini</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XLCjRg7KGz5X" target="_blank" rel="noopener noreferrer">Using Citations to Estimate the Richness of Lost Literary Heritage: the case of Latin Archaic Poetry</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Émilie Guidi, Théo Moins and Jean-Baptiste Camps</span></p>
</div>
<!-- Session 9B -->
<div class="session-block session-b">
<h3 id="session9B" alt="Session 9B: Characters and Plot (14:30-16:00)">Session 9B: Characters and Plot (14:30-16:00)</h3>
<div class="meta-data bordered-layout"><span class="meta-section">Room: TBA</span><span class="separator"> | </span><span class="meta-section">Chair: TBA</span></div>

<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/bnPeBczDT7Hu" target="_blank" rel="noopener noreferrer">Serialization and the Character-System: Measuring Narrative Concentration in French Fiction (1800–1940)</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Jean Barré, Antoine Bourgois and Thierry Poibeau</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/69AwoKhLsTFZ" target="_blank" rel="noopener noreferrer">Greimas at Scale: Evaluating LLMs for Actantial Role Classification</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Haimo Paul Stiemer, Thennal D K, Hans Ole Hatzel, Chris Biemann and Evelyn Gius</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/ZneaJKevGqeL" target="_blank" rel="noopener noreferrer">SummaryGoals: Using LLMs to Extract Character Goals from Narrative Summaries</a></span> <span class="paper-type">(short)</span><br><span class="paper-authors">Julian Häußler and Evelyn Gius</span></p>
<p class="paper-entry"><span class="paper-title"><a href="https://doi.org/10.63744/XqJPNvlA3KkF" target="_blank" rel="noopener noreferrer">Plot Twisting: Linearity and Uniformity in Literary Summaries</a></span> <span class="paper-type">(long)</span><br><span class="paper-authors">Rebecca M. M. Hicke, Sil Hamilton, David Mimno and Ross Deans Kristensen-McLachlan</span></p>
</div>
    </section>
  </div>
</div>


<!-- JS for making tabs and sections inside tabs linkable -->
<script>
function activateTabFromHash() {
    // get the current hash from the URL
    var hash = window.location.hash;
    if (hash) {
        // remove the '#' character
        var id = hash.substring(1);

        // first, try to find a radio button (tab control) with that ID
        var tabRadio = document.getElementById(id);
        if (tabRadio && tabRadio.name === 'tabset') {
            // activate the corresponding tab
            tabRadio.checked = true;
        } else {
            // if not found, try to find an element within a tab panel
            var targetElement = document.getElementById(id);
            if (targetElement) {
                // find the closest ancestor with class 'tab-panel'
                var tabPanel = targetElement.closest('.tab-panel');
                if (tabPanel) {
                    // get the id of the tab panel
                    var panelId = tabPanel.id;
                    // find the radio button whose aria-controls matches the panel id
                    var tabRadio = document.querySelector('input[name="tabset"][aria-controls="' + panelId + '"]');
                    if (tabRadio) {
                        // activate the corresponding tab
                        tabRadio.checked = true;
                    }
                }
            }
        }
    }
}

document.addEventListener("DOMContentLoaded", function() {
    activateTabFromHash();

    // update the URL hash when a new tab is selected
    var radios = document.querySelectorAll('.tabset > input[type="radio"]');
    radios.forEach(function(radio) {
        radio.addEventListener('change', function() {
            if (this.checked) {
                // update the URL hash to the radio button's ID
                history.replaceState(null, null, '#' + this.id);
            }
        });
    });
});

// listen for hash changes (e.g., when clicking on links to anchors)
window.addEventListener('hashchange', function() {
    activateTabFromHash();
});
</script>
