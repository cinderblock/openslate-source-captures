# Sources that keep failing

Written by `src/failing.ts` after each CI run. Updated 2026-12-21 12:16 PM PST (20:16Z).

A URL is listed when its final outcome, after the retries in `src/retry.ts`, wasn't a 200 in
the newest CI run and in at least 3 of the last 4. Each is something for a
developer to look into. This says how the requests went, never anything about a page's content.

CI runs counted, newest first: `2026-12-21T1937Z`, `2026-12-15T0710Z`, `2026-12-07T2327Z`, `2026-11-30T2259Z`.

## Needs a look

95 URLs failing from CI, and from home too or not tried there.

### No response. The site may be down or overloaded, or dropping our connections.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://www.sacbee.com/news/politics-government/capitol-alert/ | no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries | not tried |
| https://www.sacbee.com/news/politics-government/election/ | no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries, no response (timeout: no data) after 3 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/ | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article316832589.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article316956698.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317045348.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317051745.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317079847.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317131383.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317171649.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317172915.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317182902.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317497694.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317514817.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317765284.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/opinion/election-endorsements/article317856063.html | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |
| https://www.sacbee.com/search/ | no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries, no response (timeout: no data) after 2 tries | not tried |

### Refused (401 or 403). The site may be blocking automated requests or this address range.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://acdems.org/endorsements-3/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://apnews.com/ap-sitemap.xml | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://apnews.com/hub/california | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://apnews.com/search | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://files.santaclaracounty.gov/exjcpb1296/2026-09/qualified-list-of-local-candidates-9-28-26.pdf | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://files.santaclaracounty.gov/exjcpb1296/2026-09/qualified-list-of-local-candidates-9-28-26.pdf?VersionId=CM6jbwAVTLFIjLakj6hJku2l9KPAIxli | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://sfbike.org/news/endorsing-scott-wiener-for-congress/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://sfbike.org/news/vote-no-on-prop-g-save-sunset-dunes-park/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://sfbike.org/news/vote-yes-for-transit-funding-measures-h-and-rtm/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://sfbike.org/our-work/bike-the-vote/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://smcdems.org/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://workingfamilies.org/states/california/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://workingfamilies.org/wp-admin/admin-ajax.php | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.lacdp.org/ballotmeasures | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.lacdp.org/candidates | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| http://www.milkclub.org/endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.milkclub.org/endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.newportbeachca.gov/government/elections/general-municipal-election-november-3-2026 | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 200 | not tried |
| https://www.nfib.com/news/press-release/california-small-businesses-endorse-slate-of-candidates-for-election-to-congress/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.nfib.com/news/press-release/nfib-announces-california-ballot-proposition-choices/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.nfib.com/news/press-release/small-business-pac-endorses-30-candidates-for-the-california-legislature/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.plannedparenthoodaction.org/planned-parenthood-affiliates-california/voter-guide | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.sanbenitocounty-ca-cre.gov/home/showpublisheddocument/16343/639237846936770000 | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.sfcadc.org/cadc_11_2026_recommendations | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.sfcadc.org/endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.smdailyjournal.com/opinion/editorials/daily-journal-endorsements-for-the-san-mateo-county-november-election/article_9e726e39-e27e-4b9b-ba42-5addaf7dab5b.html | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.smdailyjournal.com/opinion/editorials/editorial-booker-brownstone-and-ruddock-for-half-moon-bay-city-council/article_79bbc030-75ba-4470-9893-2489506d8b3e.html | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.smdailyjournal.com/opinion/editorials/editorial-yes-on-measure-y/article_8a857ee4-5e2f-4bf7-920a-f92d09e47fcb.html | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.smdailyjournal.com/opinion/editorials/editorial-yes-on-measures-j-and-u-no-on-measures-l-and-aa/article_3df72153-8634-48dc-9781-ceecbd5c72e8.html | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.southbaylabor.org/2026_endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.stonewalldems.org/2026_stonewall_endorsed_candidates | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.theleaguesf.org/ | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.theleaguesf.org/june_2026_endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |
| https://www.theleaguesf.org/november_2026_endorsements | 403 after 3 tries, 403 after 3 tries, 403 after 3 tries, 403 after 3 tries | not tried |

### Rate limited (429). The site says we asked too often.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://www.bakersfield.com/opinion/our-view/our-view-experience-proven-ability-counts-in-council-races-elect-arias-bittle-crowl-kaur-to/article_a18066dd-e3f0-4720-907d-ff3746785e14.html | 429 after 3 tries, 200, 429 after 3 tries, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-kern-benefits-from-having-experienced-candidates-send-hurtado-magsig-to-state-senate/article_491edb68-fef0-4c7f-9862-8596a25690ee.html | 429 after 3 tries, 200 after 2 tries, 429 after 3 tries, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-no-on-proposition-44-initiative-harms-patients-clinics/article_4c8b8fc8-fbc1-42d9-94e3-2c001018d705.html | 429 after 3 tries, 429 after 3 tries, 200, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-yes-on-proposition-2-like-families-state-must-save-for-rainy-days/article_401338ad-e737-4dce-b801-53e972767b6f.html | 429 after 3 tries, 429 after 3 tries, 429 after 3 tries, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-yes-on-proposition-3-make-existing-tax-permanent-protect-schools/article_622f1429-97bd-44a3-bdbf-3446d6fdbe70.html | 429 after 3 tries, 429 after 3 tries, 200, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-yes-on-proposition-43-close-ballot-box-taxing-loophole/article_5466ddb0-c059-46de-8f07-fa2563c2c492.html | 429 after 3 tries, 429 after 3 tries, 429 after 3 tries, 200 | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-yes-on-proposition-5-separate-recall-from-replacement/article_de657555-69db-42a1-8037-40859d884da7.html | 429 after 3 tries, 200, 429 after 3 tries, 429 after 3 tries | not tried |
| https://www.bakersfield.com/opinion/our-view/our-view-vote-yes-on-props-1-and-37-no-on-38-bond-money-making/article_c376d3eb-adce-4345-87d1-2adb84f9b84a.html | 429 after 3 tries, 429 after 3 tries, 429 after 3 tries, 200 after 3 tries | not tried |

### A success code that isn't the page (such as 202). Often a bot check.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://ballotpedia.org/Endorsements_by_San_Francisco_Chronicle_Editorial_Board | 202 after 3 tries, 202 after 3 tries, 202 after 3 tries, 202 after 3 tries | not tried |

### Gone or moved (404 or 410). The slate may cite an address that no longer exists.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://cragop.org/2026-primary-election-endorsements/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://cragop.org/2026/03/21/california-republican-assembly-june-2026-primary-election-endorsements/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://jstreetpac.org/candidate/mike-levin/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://jstreetpac.org/candidate/sydney-kamlager/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://lagop-endorsement-lookup.vercel.app/_next/static/chunks/app/page-6de5274a16e7b1f6.js?dpl=dpl_GQ36V56UvLmxAzBWhCHYevkbNL3s | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://placerdems.org/endorsements | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://placergop.org/wp-content/uploads/Judges2026.jpeg | 404 after 3 tries, 404 after 3 tries, 522 after 3 tries, 522 after 3 tries | not tried |
| https://placergop.org/wp-content/uploads/PlacerGOP2026-VoterGuide.pdf | 404 after 3 tries, 404 after 3 tries, 522 after 3 tries, 522 after 3 tries | not tried |
| https://sfyimby.org/endorsements/2026-primary-election/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://stangop.org/endorsements/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.alamedagop.org/posts/2026-10-11-county-voter-guide | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.alamedagop.org/posts/2026-10-11-voter-guide-statewide | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.cclabor.net/2026 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.rjcpac.com/candidate/david-valadao/ | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-155.pdf#page=57 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-155.pdf#page=58 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-155.pdf#page=72 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-155.pdf#page=89 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-155.pdf#page=90 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-235.pdf#page=78 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-247.pdf#page=82 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-312.pdf#page=79 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-318.pdf#page=76 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-369.pdf#page=80 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-369.pdf#page=81 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-369.pdf#page=83 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-369.pdf#page=87 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-575.pdf#page=84 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-581.pdf#page=81 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-603.pdf#page=80 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sdvote.com/content/dam/rov/en/sb/SB-ENG-642.pdf#page=82 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 200 | not tried |
| https://www.sonomacountygop.org/s/cc_images/teaserbox_908396352.PNG?t=1791321085 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.sonomacountygop.org/s/cc_images/teaserbox_908396353.PNG?t=1791321072 | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |
| https://www.thrivelosangeles.org/voter-guide | 404 after 3 tries, 404 after 3 tries, 404 after 3 tries, 404 after 3 tries | not tried |

### Server error (5xx). The site may be overloaded, or the address behind the page changed.

| URL | CI, newest first | From home |
| --- | --- | --- |
| https://candidates.aipacpac.org/api/v2/donation-page/featured | 500 after 3 tries, 500 after 3 tries, 500 after 3 tries, 500 after 3 tries | not tried |
