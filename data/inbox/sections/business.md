Write the Business & Economics section: 1 substantive story.

- Choose a company move, an industry shift or a macro trend. It should teach how business or economics works, not just report that a price moved.
- Use kind "analysis".
- Use precise business and economics terminology; the reader wants fluency in it.
- markets_snapshot is context only. The app displays it separately, so don't write a markets story unless there is a genuine market event.

This section opens in English by default, so make the English version your best writing.

Output: write `drafts/business.json` matching `schemas/business.schema.json`.

<input>
{
 "news_feeds": [
  {
   "outlet": "Bloomberg — Markets",
   "lang": "en",
   "items": [
    {
     "ref": "bloomberg_markets#0",
     "title": "G20 Summit Brings World Leaders to Trump's Florida Resort",
     "published": "2026-12-14T18:23:56+00:00",
     "summary": "US President Donald Trump kicked off the G20 at his Florida resort Monday, welcoming leaders, including Xi Jinping, Sanae Takaichi and Narendra Modi. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#1",
     "title": "WTO Trade Barometer Shows Resilience into 2027",
     "published": "2026-12-14T18:16:42+00:00",
     "summary": "Stamatis Tsantanis , CEO of Seanergy, joined Bloomberg's Paul Sweeney and Scarlet Fu to discuss how ongoing global conflicts and AI are impacting global shipping. Marine shipping enters 2027 on sharply different earnings paths after Middle East disruptions boosted rates and shares in 2026. Tankers should stay supported by longer trade routes, Red Sea diversions and tight effective vessel supply, e"
    },
    {
     "ref": "bloomberg_markets#2",
     "title": "IMF Says Zimbabwe’s Performance Under Program Has Been Strong",
     "published": "2026-12-14T17:45:58+00:00",
     "summary": "The International Monetary Fund said it had reached agreement with Zimbabwe on the third review of the southern African country’s staff-monitored program, noting its performance “has been strong.”"
    },
    {
     "ref": "bloomberg_markets#3",
     "title": "Venezuela Oil Production Hits a Multi-Year High, Rodríguez Says",
     "published": "2026-12-14T17:42:40+00:00",
     "summary": "Venezuela’s oil production has climbed steadily since the US ousted former President Nicolás Maduro earlier this year, reaching a level not seen since 2019, the country’s acting leader said."
    },
    {
     "ref": "bloomberg_markets#4",
     "title": "Mexico Probes Suspected Deceptive Recruitment for Ukraine War",
     "published": "2026-12-14T17:39:03+00:00",
     "summary": "Mexico is stepping up efforts to locate its citizens recruited to fight in Ukraine and determine whether they were misled into joining the war, after families appealed to President Claudia Sheinbaum for help."
    },
    {
     "ref": "bloomberg_markets#5",
     "title": "Treasuries Rise as Gains Fade for US Stocks and Oil Prices",
     "published": "2026-12-14T17:34:31+00:00",
     "summary": "Treasuries rose as US stocks and oil prices failed to hold early gains, reviving demand for bonds as a risk-hedge."
    },
    {
     "ref": "bloomberg_markets#6",
     "title": "Wall Street Regulator Warns Broker-Dealers of Microcap IPO",
     "published": "2026-12-14T17:24:15+00:00",
     "summary": "Broker-dealers that help small foreign companies debut on US stock exchanges need to ensure proper supervision, beef up due diligence, and tighten anti-money laundering controls, the industry’s self-regulator said in a report."
    },
    {
     "ref": "bloomberg_markets#7",
     "title": "Nigeria Is World’s Deadliest Country After Ukraine, Report Finds",
     "published": "2026-12-14T17:17:02+00:00",
     "summary": "Nigeria is the world’s deadliest country after war-torn Ukraine, according to new analysis. David Malingha explains how security became a central issue ahead of January’s election. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#8",
     "title": "BOC Likely to Raise Neutral Rate Estimate in April, CIBC Says",
     "published": "2026-12-14T17:15:23+00:00",
     "summary": "Economists at one of the country’s largest lenders said the Bank of Canada will likely raise its estimate of the neutral rate of interest — the level that neither stimulates nor restricts economic growth."
    },
    {
     "ref": "bloomberg_markets#9",
     "title": "World Leaders Are in Florida for the G20 Summit",
     "published": "2026-12-14T17:09:00+00:00",
     "summary": "Leaders including Donald Trump, Xi Jinping, Sanae Takaichi and Narendra Modi have gathered for the G20 in Florida. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#10",
     "title": "Polymarket Fines Congressional Candidate Over Alleged $75 Bet",
     "published": "2026-12-14T17:08:32+00:00",
     "summary": "Polymarket fined and suspended an Arizona congressional candidate over an alleged $75 bet on her own race in November, in a rare public disclosure of election-related misconduct by the prediction market operator."
    },
    {
     "ref": "bloomberg_markets#11",
     "title": "Armani Works on European Restructuring Plan Ahead of Stake Sale",
     "published": "2026-12-14T17:05:25+00:00",
     "summary": "Giorgio Armani SpA is working on a plan to restructure its European business ahead of an imminent deal to sell a 15% stake in the company, according to a person familiar with the matter."
    },
    {
     "ref": "bloomberg_markets#12",
     "title": "Venezuela’s Gold Mines Draw UK-Indian Group to the Table",
     "published": "2026-12-14T17:04:47+00:00",
     "summary": "A British-Indian conglomerate is in talks with Venezuela to gain access to some of the country’s most coveted gold deposits, as the government accelerates efforts to reopen mining to foreign investment."
    },
    {
     "ref": "bloomberg_markets#13",
     "title": "Liberty Media’s Future After John Malone",
     "published": "2026-12-14T16:58:59+00:00",
     "summary": "Liberty Media CEO Derek Chang discusses life after John Malone, responds to TKO takeover speculation and reveals when MotoGP could deliver commercial success. He also explains how Kim Kardashian, celebrity culture and major consumer brands are helping F1 reach a new generation of fans. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#14",
     "title": "Trump Says US Working on Deal to Send Oil to China for Refining",
     "published": "2026-12-14T16:54:56+00:00",
     "summary": "President Donald Trump said that a deal is being worked on with China to send US oil there for refinement. Trump spoke Monday during the opening session of the Group of 20 leaders summit in Doral, Florida. China has not confirmed those talks. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#15",
     "title": "LME Puts the Squeeze on Aluminum Prices",
     "published": "2026-12-14T16:52:56+00:00",
     "summary": "Aluminum supply is expected to grow, but new metal hasn’t reached the market fast enough to ease today’s squeeze. Morgan Stanley’s Amy Gower joins Bloomberg Open Interest to explain how Russian aluminum in LME warehouses and strong regional premiums are adding pressure, and why copper could still see some upside. (Source: Bloomberg)"
    },
    {
     "ref": "bloomberg_markets#16",
     "title": "European Gas Drops Below €70 for First Time This Heating Season",
     "published": "2026-12-14T16:34:06+00:00",
     "summary": "European natural gas slumped below €70 a megawatt-hour for the first time this heating season, a sharp turnaround for a market that’s been gripped by fears of a fresh energy crisis."
    },
    {
     "ref": "bloomberg_markets#17",
     "title": "LME Makes Third Intervention to Rein In Aluminum Squeeze",
     "published": "2026-12-14T13:48:23+00:00",
     "summary": "The London Metal Exchange will impose stricter controls to limit the short-term impact of a historic squeeze in the aluminum market, making a third intervention in a bid to maintain orderly trading."
    },
    {
     "ref": "bloomberg_markets#18",
     "title": "Oracle Growth Unlikely to Save Stock From Worst Year Since 2001",
     "published": "2026-12-14T11:13:34+00:00",
     "summary": "Oracle Corp.’s earnings report this afternoon is expected to show strong revenue growth, yet that alone is unlikely to boost a stock that’s on pace for its worst annual performance in 25 years."
    },
    {
     "ref": "bloomberg_markets#19",
     "title": "US Stocks Drop as Risk-Off Sentiment Prevails: Markets Wrap",
     "published": "2026-12-13T22:06:20+00:00",
     "summary": "US stocks declined while investors braced for Oracle Corp.’s earnings after the close and more inflation data this week."
    }
   ]
  },
  {
   "outlet": "Financial Times",
   "lang": "en",
   "items": [
    {
     "ref": "ft_home#0",
     "title": "Wall Street banks bullish on Anthropic as quiet period ends",
     "published": "2026-12-14T18:30:36+00:00",
     "summary": "A total of 46 out of 50 lenders and research groups open coverage with ‘buy’ ratings"
    },
    {
     "ref": "ft_home#1",
     "title": "Trump Media group’s merger with nuclear fusion company approved",
     "published": "2026-12-14T17:52:19+00:00",
     "summary": "Lossmaking companies to merge in bid to commercialise reaction that powers the Sun in latest pivot for the entity behind Truth Social"
    },
    {
     "ref": "ft_home#2",
     "title": "Putin takes aim at sanctions and Ukraine’s leadership in G20 address",
     "published": "2026-12-14T17:20:19+00:00",
     "summary": "Range of issues from AI regulation and cyber security to trade tensions and wars will be discussed at US president’s golf resort"
    },
    {
     "ref": "ft_home#3",
     "title": "Nscale executive accused of stealing trade secrets from rival",
     "published": "2026-12-14T16:45:47+00:00",
     "summary": "Lawsuit filed by Applied Digital accused UK neocloud’s chief revenue officer of ‘ongoing corporate espionage’ after leaving competitor"
    },
    {
     "ref": "ft_home#4",
     "title": "How Eisenkot can turn the page on Israel’s Netanyahu era",
     "published": "2026-12-14T12:59:41+00:00",
     "summary": "Progress on peace with the Palestinians cannot be put into the ‘too difficult’ basket"
    },
    {
     "ref": "ft_home#5",
     "title": "In praise of pointless diplomacy",
     "published": "2026-12-14T12:52:15+00:00",
     "summary": "‘Nothing burger’ summits can help to build trust — and four US-China leader-level meetings in a year is unprecedented"
    },
    {
     "ref": "ft_home#6",
     "title": "Chip-backed AI debt deals surpass $200bn",
     "published": "2026-12-14T09:24:54+00:00",
     "summary": "New asset class to outpace data centre debt in coming years but lenders could be exposed to risk of depreciation"
    },
    {
     "ref": "ft_home#7",
     "title": "Xi warns EU against ‘de-Sinicising’ trade as G20 opens",
     "published": "2026-12-14T09:10:31+00:00",
     "summary": "Chinese president’s comments include rare acknowledgment of Beijing’s trade ‘imbalances’ with bloc"
    },
    {
     "ref": "ft_home#8",
     "title": "Markets are not scared enough",
     "published": "2026-12-14T06:30:09+00:00",
     "summary": "Fear is spreading but capitulation is a ways off"
    },
    {
     "ref": "ft_home#9",
     "title": "China keeps disappointing even the pessimists",
     "published": "2026-12-14T05:00:19+00:00",
     "summary": "The world’s worst-performing major stock market reveals a lot about the country’s problems"
    },
    {
     "ref": "ft_home#10",
     "title": "US stocks to shake off AI jitters with double-digit gains in 2027, say Wall Street banks",
     "published": "2026-12-14T05:00:10+00:00",
     "summary": "Big lenders bet that tech sell-off has run its course with bullish forecasts"
    },
    {
     "ref": "ft_home#11",
     "title": "SoftBank bet the house on AI. Now its gamble is under threat",
     "published": "2026-12-14T05:00:10+00:00",
     "summary": "Collapsing share prices and credit market warning signs are forcing Masayoshi Son’s Japanese investment group on to the defensive"
    }
   ]
  },
  {
   "outlet": "TheMarker",
   "lang": "he",
   "items": [
    {
     "ref": "themarker#0",
     "title": "לעוד שנה לפחות: בנק ישראל מחדש את המגבלות על מבצעי הקבלנים",
     "published": "2026-12-14T18:33:41+00:00",
     "summary": "המגבלות שבנק ישראל קבע למבצעי הקבלנים והלוואות הבלון יחודשו עד 31 בדצמבר 2027 לאחר \"בחינה של סיכון האשראי לענף הבינוי והנדל\"ן ולשוק הדיור\""
    },
    {
     "ref": "themarker#1",
     "title": "מדדי וול סטריט עברו לירידות; דאו ג'ונס נסוג ב–0.7%",
     "published": "2026-12-14T17:17:00+00:00",
     "summary": "תקלה במיקרוסופט גרמה לשיבושי מאות טיסות ■ הבורסה בטוקיו עלתה בכמעט 2% בסיום יום המסחר באסיה ■ הנפט נסחר במעט יותר מ–85 דולר לחבית; הביטקוין נמוך מ–48 אלף דולר"
    },
    {
     "ref": "themarker#2",
     "title": "כוונות טובות לא יספיקו: נתניהו כבר אורב לסדק בממשלת איזנקוט",
     "published": "2026-12-14T15:52:13+00:00",
     "summary": "כמה בתים צריך ראש אופוזיציה, כמה עולה נסיעה במונית בפריז, וכמה ישלם בסופו של דבר יאיר לוינשטיין על מניות אלטשולר שחם? ■ כל מה שצריך לדעת על היום שהיה בכלכלה"
    },
    {
     "ref": "themarker#3",
     "title": "לשנות את תפיסת ההצלחה: אם סיימת 12 שנות לימוד, מה תוכל להתחיל לעשות?",
     "published": "2026-12-14T15:34:43+00:00",
     "summary": "בעוד שהממשלה החדשה מגבשת את תוכניותיה לשנים הקרובות, מי מסייע לצעירים שלנו לגבש את תוכניותיהם לעתיד?"
    },
    {
     "ref": "themarker#4",
     "title": "הממשלה הקימה ארבע ועדות חקירה בגוף אחד. מה הסיכוי לתשובות בתוך שנתיים?",
     "published": "2026-12-14T15:32:35+00:00",
     "summary": "ועדת החקירה הממלכתית לאירועי 7 באוקטובר צפויה להיות הוועדה היקרה ביותר בתולדות ישראל ■ חמשת חבריה יידרשו לחקור יותר מ–11 שנים של מדיניות הממשלה ושל פעילותה בעזה ■ עוד לפני שהם מונו, היא נאלצת להתמודד עם ערעור פוליטי על הלגיטימיות שלה"
    },
    {
     "ref": "themarker#5",
     "title": "אחרי ארבע שנים של ניהול ללא סמכות: בחירת מנהל לאגף הרישוי נדחתה למועד לא ידוע",
     "published": "2026-12-14T15:22:04+00:00",
     "summary": "יוסי נזרי שימש כמנהל אגף הרישוי אף שלא מונה רשמית ולא עמד בתנאי הסף, והמכרז למשרה פורסם רק אחרי שסיים תואר אקדמי, כך נחשף ב-TheMarker באוקטובר ■ לפי משרד התחבורה, כינוס ועדת הבוחנים במכרז לתפקיד מנהל האגף הוקפא, ובנציבות מסרו כי המועד נדחה ■ בלשכת השרה החדשה, קרן טרנר, יבחנו מינויים בעייתיים נוספים מתקופת רגב"
    },
    {
     "ref": "themarker#6",
     "title": "מנכ\"ל ויזה בישראל: \"בעבר המזומן היה המתחרה העיקרי, אבל הגענו לרוויה יחסית\"",
     "published": "2026-12-14T14:43:34+00:00",
     "summary": "בשבוע שעבר חתם הבנק הבינלאומי על שיתוף פעולה עם ויזה בהעברות כספים לחו\"ל ■ מנכ\"ל ויזה העולמית בישראל, גרי לסקי, מסביר כי זה חלק מהשינוי האסטרטגי של החברה ■ גם המתחרה מאסטרקארד מציעה תשתית להעברות כספים בינלאומיות"
    },
    {
     "ref": "themarker#7",
     "title": "אחרי העליות בשנים האחרונות: האם הבורסה בת\"א עדיין זולה, ולאן יזרום הכסף ב–2027",
     "published": "2026-12-14T14:40:27+00:00",
     "summary": "כלכלני לידר שוקי הון משרטטים את מפת ההשקעות לשנה הקרובה: חברות הביטחון כמו אלביט ונקסט ויז'ן רחוקות מסוף הסייקל, מכרזי המטרו מתקרבים — ובנדל\"ן המיליארדים זורמים לחוות השרתים על חשבון המשרדים"
    },
    {
     "ref": "themarker#8",
     "title": "המיליונים של מעונות נתניהו: האם יחקרו את העיכוב בשיפוץ בלפור?",
     "published": "2026-12-14T14:10:37+00:00"
    },
    {
     "ref": "themarker#9",
     "title": "\"העיר הזולה בישראל תהפוך לעיר היקרה בישראל\": הקרב נגד המע\"מ באילת",
     "published": "2026-12-14T14:03:54+00:00",
     "summary": "בעקבות כוונת האוצר לבטל את הפטור ממע\"מ באילת כדי לחסוך 2.5 מיליארד שקל בשנה, זימן ראש העירייה את בכירי המסחר והמלונאות לדיון חירום ■ המשתתפים מזהירים מפגיעה אנושה בעסקים ומבריחת תושבים: \"לאילת אין זכות קיום בלי הפטור\""
    },
    {
     "ref": "themarker#10",
     "title": "חוזרים לקנות מתחת לבית: הקרב על המסחר בשכונות החדשות",
     "published": "2026-12-14T14:02:49+00:00",
     "summary": "הקורונה והמלחמה חיזקו את המסחר השכונתי, שמושך לפי בדיקה כרבע מכוח הקנייה החודשי של משקי הבית ■ הרשתות סוגרות חוזים בשכונות חדשות עוד לפני האכלוס, אך קשה לדעת אילו חנויות יצליחו — וכשיש יותר מדי, חלקן נותרות ריקות"
    },
    {
     "ref": "themarker#11",
     "title": "אפרת טובלי (אביאני) תמונה למנכ\"לית משרד החקלאות",
     "published": "2026-12-14T13:46:50+00:00",
     "summary": "מינויה נעשה על ידי שר החקלאות אלעזר שטרן וכפוף לאישור הוועדה למינויים בכירים ושל הממשלה ■ טובלי (אביאני) כיהנה בתפקידים שונים במשרד, בין היתר כיועצת המשפטית"
    },
    {
     "ref": "themarker#12",
     "title": "הבנק הפדרלי הגביר את הלחץ — ומכונת הכסף של וול סטריט מתחילה להיסדק",
     "published": "2026-12-14T13:18:54+00:00",
     "summary": "אנליסטים סבורים כי העלאות הריבית בארה\"ב יימשכו במחצית הראשונה של 2027 ■ העלאת הריבית בשבוע שעבר, השנייה מתחילת השנה, באה בעיתוי גרוע למשקיעים — על רקע התחדשות הספקות לגבי הרווחיות של ענף הבינה המלאכותית"
    },
    {
     "ref": "themarker#13",
     "title": "אבי שמחון התפטר מתפקיד יו\"ר המועצה הלאומית לכלכלה — טרכטנברג עשוי לשוב אליו",
     "published": "2026-12-14T13:01:09+00:00",
     "summary": "אבי שמחון הודיע לאיזנקוט שיסיים את תפקידו כיו\"ר המועצה הלאומית לכלכלה בסוף החודש ■ לא מן הנמנע שמי שיחליף אותו יהיה מנואל טרכטנברג — ממייסדי מפלגת ישר ומי שהיה הראשון שעמד בראש המועצה"
    },
    {
     "ref": "themarker#14",
     "title": "שאול מרידור: \"המשק הישראלי הוא משק פתוח. הוא לא יכול לשרוד משטר סנקציות. נקודה\"",
     "published": "2026-12-14T12:34:28+00:00",
     "summary": "מרידור נאם בכנס של המשרד, ואמר כי \"אנחנו צריכים להילחם בתופעות קיצוניות בחברה הישראלית שהיום מעצבות את איך שאנחנו נראים בעולם. זה מתחיל בטרור יהודי ביהודה ושומרון\" ■ לפי אומדן משרד התעשייה, היצוא הישראלי יגיע ב-2026 ל-178 מיליארד דולר – 5.5% יותר מ-2025, שהייתה שנת שיא"
    },
    {
     "ref": "themarker#15",
     "title": "\"החתימות מגיעות ליאיר\": המתמודד מול יאיר כץ לתפקיד מזכיר ועד התעשייה האווירית עתר להסתדרות",
     "published": "2026-12-14T12:07:20+00:00",
     "summary": "כאשר אשר אלפסי ביקש לאסוף את החתימות הדרושות להתמודדותו על תפקיד מזכיר ועד עובדי התעשייה האווירית הוא גילה שהעובדים מפחדים לחתום, מחשש שזהותם תיחשף בפני המזכיר המכהן יאיר כץ ■ אלפסי עתר לרשות השיפוט של ההסתדרות הכללית החדשה ■ כץ: \"רשימת החותמים חסויה. הבחירות יתנהלו בהליך דמוקרטי ותקין\""
    },
    {
     "ref": "themarker#16",
     "title": "חולשת הנדל\"ן הגיעה ללב אזור הביקוש: למכרז הסינרמה לא הוגשה שום הצעה",
     "published": "2026-12-14T12:02:47+00:00",
     "summary": "עיריית תל אביב שיווקה קרקע למגדל בן 46 קומות בעירוב שימושים עם מחיר מינימום של 550 מיליון שקל ■ בצומת הרחובות יגאל אלון ויצחק שדה מתוכננים שלושה מגדלים ועוד בניין של 7 קומות ■ שמאי המקרקעין ארז כהן: \"אני לא רואה חזרה לביקוש למשרדים בסדר גודל כזה בחמש השנים הקרובות\""
    },
    {
     "ref": "themarker#17",
     "title": "קוואמקור גייסה עוד 34 מיליון דולר ורוצה להפעיל מחשב קוונטי כבר בסוף 2027",
     "published": "2026-12-14T12:00:01+00:00",
     "summary": "קוואמקור (QuamCore) הישראלית מפתחת מחשב קוונטי שיהיה קטן וזול יותר מאלה שמיוצרים בשיטות התכנון המקובלות כיום — ושיוכל לצרוך כאלפית מהחשמל שהם צורכים"
    },
    {
     "ref": "themarker#18",
     "title": "קרן פימי והאפאג־לויד הגישו מתווה חדש לעסקת צים",
     "published": "2026-12-14T11:51:27+00:00",
     "summary": "העסקה הקודמת נדחתה על ידי הרשויות, וכעת מוצעת ערבות של ממשלת גרמניה לקיום ההתחייבויות כלפי צים החדשה מצד האפאג־לויד ■ לפי ההצעה החדשה, צי האוניות של צים החדשה יגדל מ–16 ל–25 ■ ועד העובדים: \"ההצעה לרכישת צים על ידי חברה בבעלות קטארית־סעודית - אותה הצעה בעטיפה חדשה\""
    },
    {
     "ref": "themarker#19",
     "title": "הראל ויזל: \"על כל זיכיון יש 8 ישראלים שמלכלכים אחד על השני. זאת שיטה ישראלית\"",
     "published": "2026-12-14T11:36:45+00:00",
     "summary": "מנכ\"ל קבוצת פוקס, הראל ויזל, התייחס בוועידת הקניונים באילת לתחרות בין יזמים על מותגים כמו ספורה ויוניקלו — ולקושי להביא רשתות זרות לישראל ■ בדיון עלתה גם המחלוקת בין הרשתות לקניונים סביב דמי השכירות והניהול"
    },
    {
     "ref": "themarker#20",
     "title": "קדחת חניוני הענק של ישראל: אושרה הקמת חנה־וסע בפאתי ירושלים",
     "published": "2026-12-14T11:21:10+00:00"
    },
    {
     "ref": "themarker#21",
     "title": "תנועת ההשכלה: 57% מהמגרים מישראל בגילי 64-25 ב-2025 היו בעלי תואר אקדמי",
     "published": "2026-12-14T11:00:24+00:00",
     "summary": "כ-70 אלף ישראלים הוגדרו כמהגרים ישראלים יוצאים ב-2025, לעומת כ-50 אלף שנוספו לאוכלוסייה בעקבות הגירה"
    },
    {
     "ref": "themarker#22",
     "title": "משרד הביטחון הזמין מאלביט מערכת לייזר אווירית בחצי מיליארד דולר; המניה מזנקת",
     "published": "2026-12-14T09:47:52+00:00",
     "summary": "מהעסקה ניתן ללמוד על העלויות הכבדות שמערכת הביטחון תצטרך לשאת בהן עם המשך הכניסה לעולם הלייזר בשנים הקרובות ■ משרד הביטחון שילם עד היום יותר מ–2 מיליארד שקל עבור מערכת אור איתן ■ ביום רביעי תובא לאישור בפרלמנט הגרמני עסקת ענק לרכש רקטות במיליארדי יורו, רובן מתוצרת אלביט"
    },
    {
     "ref": "themarker#23",
     "title": "סדר אירופי חדש מתחיל להסתמן — והוא ישפיע על הכלכלה והמשקיעים",
     "published": "2026-12-14T09:45:27+00:00",
     "summary": "המשקיעים מתחילים להתרגל לרעיון שמארין לה פן ואליס ויידל עשויות להוביל את אירופה ■ מהי המדיניות הכלכלית שמציע הימין הקיצוני — והאם היא ישימה ותועיל לכלכלת האיחוד המדשדשת?"
    },
    {
     "ref": "themarker#24",
     "title": "הראל ויזל על הפגישה האחרונה עם אופיר שריד: \"התחבקנו במשך חמש דקות, שנינו עם דמעות\"",
     "published": "2026-12-14T09:31:32+00:00",
     "summary": "הראל ויזל וליאורה עופר נפרדו בנאומיהם בוועידת הקניונים ממנכ\"ל מליסרון אופיר שריד, שמת בספטמבר ממחלה ■ \"אמרתי לו 'אתה ואני כמו זוג נשוי'\", סיפר ויזל"
    }
   ]
  },
  {
   "outlet": "WSJ — Markets",
   "lang": "en",
   "items": [
    {
     "ref": "wsj_markets#0",
     "title": "Goldman Sachs Sets Record With $134 Million Deal Fee",
     "published": "2026-12-14T18:42:00+00:00",
     "summary": "The bank represented Insmed in its $41 billion sale to Sanofi, and it is in line to earn the largest disclosed M&A fee for a single bank."
    },
    {
     "ref": "wsj_markets#1",
     "title": "Risk of Correction in Dollar Seems to Be Growing",
     "published": "2026-12-14T18:02:00+00:00",
     "summary": "The dollar embarked on its eighth consecutive weekly gain; however, the risk of a correction seems to be growing, analysts at Scotiabank wrote."
    },
    {
     "ref": "wsj_markets#2",
     "title": "Financial Services Roundup: Market Talk",
     "published": "2026-12-14T17:24:00+00:00",
     "summary": "Find insight on Ebitcoin, European insurance stocks and more in the latest Market Talks covering Financial Services."
    },
    {
     "ref": "wsj_markets#3",
     "title": "Basic Materials Roundup: Market Talk",
     "published": "2026-12-14T17:24:00+00:00",
     "summary": "Find insight on gold’s selloff, Whitehaven Coal’s mine-stake acquisition and more in the latest Market Talks covering Basic Materials."
    },
    {
     "ref": "wsj_markets#4",
     "title": "Tech, Media & Telecom Roundup: Market Talk",
     "published": "2026-12-14T17:23:00+00:00",
     "summary": "Find insight on Enghouse Systems, Anthropic and more in the latest Market Talks covering Technology, Media and Telecom."
    },
    {
     "ref": "wsj_markets#5",
     "title": "Energy & Utilities Roundup: Market Talk",
     "published": "2026-12-14T17:23:00+00:00",
     "summary": "Find insight on Serica Energy, BP, Bangchak Corp. and more in the latest Market Talks covering Energy and Utilities."
    },
    {
     "ref": "wsj_markets#6",
     "title": "Health Care Roundup: Market Talk",
     "published": "2026-12-14T17:23:00+00:00",
     "summary": "Find insight on AstraZeneca, Novo Nordisk, Bausch Health and more in the latest Market Talks covering Health Care."
    },
    {
     "ref": "wsj_markets#7",
     "title": "Dow Leads U.S. Stocks Lower",
     "published": "2026-12-14T17:15:00+00:00",
     "summary": "U.S. stocks slipped as sentiment remained fragile, with investors questioning the sustainability of AI demand and the impact of the Federal Reserve’s hawkish shift on the economy."
    },
    {
     "ref": "wsj_markets#8",
     "title": "Real-Estate Investors Have Found a Neat New Way to Offset Tax: Buy a Carwash",
     "published": "2026-12-14T15:49:00+00:00",
     "summary": "Property owners are buying carwash businesses because their favorable tax treatment under Trump’s tax law helps offset capital gains."
    },
    {
     "ref": "wsj_markets#9",
     "title": "Gold Extends Retreat as Rate Expectations, Dollar Weigh",
     "published": "2026-12-14T15:49:00+00:00",
     "summary": "Gold futures extended early losses amid expectations of further Fed interest-rate increases."
    },
    {
     "ref": "wsj_markets#10",
     "title": "U.S. Treasury Yields Lower to Start Week of Key Inflation Data",
     "published": "2026-12-14T14:24:00+00:00",
     "summary": "Treasury yields were lower to kick off a week that includes key inflation data and a speech from New York Fed President John Williams."
    },
    {
     "ref": "wsj_markets#11",
     "title": "Oil Futures Pick Up on Lingering Geopolitical Risk",
     "published": "2026-12-14T14:20:00+00:00",
     "summary": "Oil futures picked up moderately from last week’s losses with Houthi attacks on Saudi Arabia and shipping risks in the Strait of Hormuz keeping some risk premium in the price."
    },
    {
     "ref": "wsj_markets#12",
     "title": "11 of the Best Financial Advisor Companies: Well-Known Fiduciary Investment Firms to Consider",
     "published": "2026-12-14T14:06:00+00:00",
     "summary": "We analyzed everything from advisor credentials to fees to portfolio options at some of the larger and more well-known registered investment advisor firms, to help you select a firm that could best connect you with a fiduciary financial advisor."
    },
    {
     "ref": "wsj_markets#13",
     "title": "U.S. Natural Gas Futures Give Back Gains",
     "published": "2026-12-14T14:03:00+00:00",
     "summary": "U.S. natural gas futures extended their pullback from Friday’s intraday move above $4."
    },
    {
     "ref": "wsj_markets#14",
     "title": "The Startup Racing to Put Mini Nuclear Reactors on Military Bases—and in Space",
     "published": "2026-12-14T12:00:00+00:00",
     "summary": "Antares has raised nearly $1 billion this year in an effort to deliver reactors to the U.S. military beginning in 2028."
    },
    {
     "ref": "wsj_markets#15",
     "title": "Shipping Giant Hapag-Lloyd Revises Offer for Israeli Carrier Zim",
     "published": "2026-12-14T11:41:00+00:00",
     "summary": "Hapag-Lloyd hopes the new terms will ease the Israeli government’s national-security concerns and pave the way for it to agree to the deal."
    },
    {
     "ref": "wsj_markets#16",
     "title": "Carlsberg’s India Business Seeks $2.65 Billion Valuation in IPO",
     "published": "2026-12-14T11:32:00+00:00",
     "summary": "Carlsberg is listing its India business, offering up to 86.4 million shares in an initial public offering."
    },
    {
     "ref": "wsj_markets#17",
     "title": "Your Hot Growth Stocks Are Officially in the Bargain Bin",
     "published": "2026-12-14T11:31:00+00:00",
     "summary": "Plus, the AI boom’s weakest link"
    },
    {
     "ref": "wsj_markets#18",
     "title": "A Market Downturn Could Change the Math for New Retirees",
     "published": "2026-12-14T10:53:00+00:00",
     "summary": "Plus, a bungled attack signals a new phase in Iran’s covert war, and the G-20 pumps up the new epicenter for wealth and power."
    },
    {
     "ref": "wsj_markets#19",
     "title": "2027 Will Be the Year of the Chip-Backed Bond",
     "published": "2026-12-14T10:30:00+00:00",
     "summary": "Shorter-term financing backed by chips could help the market adjust."
    },
    {
     "ref": "wsj_markets#20",
     "title": "European Chip Stocks Rise as AI Sentiment Steadies — Market Talk",
     "published": "2026-12-14T10:07:00+00:00",
     "summary": "Shares of European semiconductor companies edged higher as sentiment around stocks exposed to AI showed signs of improvement."
    },
    {
     "ref": "wsj_markets#21",
     "title": "Stock Market Today: Stocks Slip to Start the Week",
     "published": "2026-12-14T09:54:23+00:00",
     "summary": "Oracle earnings due after the bell"
    },
    {
     "ref": "wsj_markets#22",
     "title": "Rio Tinto Expects to Raise Iron Ore, Copper Output Next Year",
     "published": "2026-12-14T09:30:00+00:00",
     "summary": "The ramp-up of a big iron-ore project in Guinea and an underground copper operation in Mongolia are set to increase production."
    },
    {
     "ref": "wsj_markets#23",
     "title": "Asian Equities Rise as Tech Stocks Rebound",
     "published": "2026-12-14T06:56:00+00:00",
     "summary": "Risk sentiment improved after oil prices and Treasury yields closed lower last week."
    },
    {
     "ref": "wsj_markets#24",
     "title": "Americans Headed Into Retirement Are Loaded With Stocks—and Rethinking the Risks",
     "published": "2026-12-14T02:00:00+00:00",
     "summary": "Over 60% of portfolios for investors ages 60 to 64 were allocated to equities last year, up from 53% in 2012."
    }
   ]
  }
 ],
 "markets_snapshot": {
  "TA35": {
   "symbol": "TA35.TA",
   "last": 4229.2998,
   "prev_close": 4149.3901,
   "change_pct": 1.93,
   "as_of": "2026-12-14"
  },
  "SP500": {
   "symbol": "^GSPC",
   "last": 7043.4399,
   "prev_close": 7066.1699,
   "change_pct": -0.32,
   "as_of": "2026-12-14"
  },
  "USDILS": {
   "symbol": "ILS=X",
   "last": 3.3426,
   "prev_close": 3.3043,
   "change_pct": 1.16,
   "as_of": "2026-12-14"
  },
  "BRENT": {
   "symbol": "BZ=F",
   "last": 85.28,
   "prev_close": 84.77,
   "change_pct": 0.6,
   "as_of": "2026-12-14"
  },
  "BTC": {
   "symbol": "BTC-USD",
   "last": 46648.75,
   "prev_close": 47585.7734,
   "change_pct": -1.97,
   "as_of": "2026-12-14"
  }
 },
 "recent_weekly_concepts": [
  "Price Elasticity of Demand",
  "Concept of the day: Monetary-policy transmission",
  "Operating leverage",
  "Price discrimination: why you and the seat next to you paid different prices",
  "Network effects: why some products get more valuable the more people use them",
  "Economies of scale: why getting bigger makes things cheaper",
  "Network effects: why some products get more valuable as more people use them",
  "Price elasticity of demand (אלסטיות מחיר של ביקוש)",
  "Network effects: why some products get more valuable the more people use them",
  "Network effects: why some products get more valuable as more people use them",
  "Network effects: why some products get more valuable the more people use them",
  "Concept of the day: Margin of safety",
  "Network effects: why some products get more valuable as more people use them",
  "Network effects: why some products get better the more people use them",
  "Concept of the day: Operational risk",
  "Capital gains tax: why the sale price is never the whole story",
  "Unit economics",
  "Network effects: why the biggest product usually keeps winning",
  "Network effects",
  "Network effects: why some products get more valuable the more people use them",
  "Price elasticity of demand",
  "Network effects (אפקט רשת)",
  "Price elasticity of demand",
  "Network effects: why the biggest platform keeps winning",
  "Network effects: why some products get unstoppable once they're big enough",
  "Tuck-in acquisitions: buying a small company to get a capability, not a revenue stream",
  "Network Effects: Why Some Products Get More Valuable As More People Use Them",
  "The agency problem: when the people running the company aren't the people who own it",
  "Network Effects (אפקט הרשת)",
  "Unit Economics: What One Customer Is Actually Worth"
 ]
}
</input>