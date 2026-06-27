<html><head></head><body><h1>Job-Demand Dashboard — Database Design</h1>
<blockquote>
<p>Django + Next.js · Adzuna API</p>
<p>This document defines the schema for data the app <strong>owns</strong>. Live job postings from Adzuna are <strong>not stored as tables</strong> — they live in Django's cache (TTL) and are refetched from Adzuna when they expire.</p>
</blockquote>
<hr>
<h2>1. Stored in the DB vs. Cached</h2>

Type | What | How it's kept
-- | -- | --
Stored in DB | Accounts, favourites, saved searches, daily analytics | Permanent tables
Cached, not stored | Live job listings, salary histograms, regional / trend data | Django cache (refetched from Adzuna on TTL expiry)


<blockquote>
<p>Adzuna postings only sit in the cache briefly, but CSV postings must be <strong>stored permanently</strong>, so a separate table is required. <code>FAVOURITE_JOBS</code> can't be reused because it's per-user data.</p>
</blockquote>
<hr>
<h2>4. Considerations for CSV Import</h2>
<p>Once CSV postings are stored in the DB, the listings shown on screen come from <strong>two sources</strong>:</p>
<ol>
<li>The <code>JOB_POSTINGS</code> table (our postings)</li>
<li>The Adzuna cache (external postings)</li>
</ol>
<p>So decide up front how the frontend (<code>JobList.js</code>) <strong>merges</strong> them:</p>
<ul>
<li>Merge into one list → needs combining logic in the backend</li>
<li>Split into tabs → "External postings" / "Our postings"</li>
</ul>
<hr>
<h2>5. Three Things to Remember</h2>
<ol>
<li><strong>User data is one-to-many</strong> — one USERS row owns many FAVOURITE_JOBS and SAVED_SEARCHES rows.</li>
<li><strong>Analytics stands alone</strong> — DEMAND_SNAPSHOTS has no user link; it's global data built by a daily job.</li>
<li><strong>Adzuna postings are cached, not modeled</strong> — the DB only holds data you own. Only CSV postings are stored, in <code>JOB_POSTINGS</code>.</li>
</ol></body></html>