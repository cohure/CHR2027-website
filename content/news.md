---
title: "News"
date: 2021-02-19T16:05:25+01:00
---

<style>
    div.news {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(min(320px, 100%), 1fr));
        grid-column-gap: 24px;
        grid-row-gap: 24px;
    }
    .announce {
        /*border: 1px solid;*/
        display: flex;
        flex-direction: column;
    }

    .announce .content {
        padding: 0 0rem 1rem 0rem;
        display: flex;
        flex-direction: column;
        flex-grow: 1;
    }

    .announce .content h3 {
        margin-bottom: 0px;
    }
    .announce img {
        width: 100%;
        aspect-ratio: 2/1;
        object-fit: cover;
        object-position: 100% 0;
    }

    p {
        font-size: 1rem;
    }

    .link-button {
        display: inline-block;
        padding: 0.5rem 1rem;
        border: 1px solid;
        border-radius: 24px;
        margin-top: auto;
        align-self: flex-start;
        text-decoration: none !important;
    }
</style>

<div class="news">
    <div class="announce">
        <img src="/images/Deansgate-Manchester.jpg" alt="Manchester skyline around Deansgate">
        <div class="content">
            <h3>CHR2027 Proceedings Are Now Available</h3>
            <p>
                All 120 papers from CHR2027 are now free to read in Volume 7 of the <em>Anthology of Computers and the Humanities</em>, edited by Evelyn Gius, Giovanni Colavizza and Kaspar Beelen.
            </p>
            <a class="link-button" href="https://anthology.ach.org/volumes/vol0007/" target="_blank" rel="noopener noreferrer" aria-label="Read the CHR2027 proceedings (opens in a new tab)">
                Read the Proceedings
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="/bursaries/">
            <img src="/images/manchester-library.jpg" alt="Manchester Central Library and St Peter's Square">
        </a>
        <div class="content">
            <h3>Five CHR2027 Bursaries Available</h3>
            <p>
                Digital Scholar is offering five bursaries of €500 each to support eligible early-career researchers presenting at CHR2027 in Manchester. Applications close on 6 November 2026.
            </p>
            <a class="link-button" href="/bursaries/" aria-label="Read about CHR2027 bursaries and how to apply">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="https://computational-humanities-research.org/news/vacancy-communications">
            <img src="/images/vacancy-communications.jpeg" alt="Vacancy for Communications Officer">
        </a>
        <div class="content">
            <h3>Vacancy for Communications Officer</h3>
            <p>
            The Society of Computational Humanities Research (SCHR) is seeking a Communications Officer to join its board. This newly established role reflects the Society's growth and its ...
            </p>
            <a class="link-button" href="https://computational-humanities-research.org/news/vacancy-communications" aria-label="Read the vacancy">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="/keynotes">
            <img src="/images/keynotes2027.png" alt="CHR2027 Keynote Speakers">
        </a>
        <div class="content">
            <h3>Keynote Speakers Announced</h3>
            <p>
                We are delighted to announce the first keynote speakers for <strong>CHR2027</strong>:
                <strong>Katherine McDonough</strong> (Lancaster University) and
                <strong>Fotis Jannidis</strong> (University of Würzburg). Their work spans ...
            </p>
            <a class="link-button" href="/keynotes" aria-label="Read more about the keynote speakers">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="https://computational-humanities-research.org/hosting_2027">
            <img src="/images/CHR announcements_2027.jpeg" alt="Call for Bids">
        </a>
        <div class="content">
            <h3>Call for Bids to Host CHR</h3>
            <p>
                The Board of the Computational Humanities Society hereby invites proposals to host the annual CHR conference...
            </p>
            <a class="link-button" href="https://computational-humanities-research.org/hosting_2027" aria-label="Read the Call for Bids">
                Read More
            </a>
        </div>
    </div>
    <div class="announce">
        <a href="/cfp">
            <img src="/images/CFP2027.001.jpeg" alt="Call for Papers">
        </a>
        <div class="content">
            <h3>Call for Papers</h3>
            <p>
                The Call for Papers for the Computational Humanities Research 2027 conference is now open. CHR2027 continues its tradition of providing a dedicated platform for presenting computational work that bridges formal methods and traditional inquiry in the arts and humanities...
            </p>
            <a class="link-button" href="/cfp" aria-label="Read the Call for Papers">
                Read More
            </a>
        </div>
    </div>
</div>
