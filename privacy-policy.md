# Yumu Drop — Privacy Policy

[Türkçe](gizlilik-politikasi.md) · [Terms of service](terms-of-service.md) · [Deleting your data](#delete)

Last updated: 25 December 2026

Yumu Drop is developed under the **YEETS! Games** brand. For privacy
questions and deletion requests, contact
[yeetsgames45@gmail.com](mailto:yeetsgames45@gmail.com).

**Data controller: BERK İÇLİ (operating under the YEETS! Games brand).**

## In short

- You can play Yumu Drop without an account. The game is for ages 13 and
  over.
- The game shows **ads** through Google's AdMob service. For ads, Google
  processes your device's advertising ID, your IP address and information
  about how you use the app ([Ads](#ads)).
- The **online leaderboard** is optional. When you select **JOIN** (KATIL),
  or tick the leaderboard box at first launch, the game creates an
  anonymous account for you and your score is stored on a server abroad
  ([Online leaderboard](#leaderboard)).
- The **Coin wallet** is optional. When you select **OPEN WALLET** (CÜZDANI
  AÇ), a separate anonymous account is created; your Coin and what you
  bought with Coin are stored on the same server. Linking the wallet to a
  Google account is optional too.
- **Real-money purchases** are optional and go through Google Play; we do not
  receive your card details. The ad removal record stays on your device; the
  order record of Coin packs is kept on our server
  ([Coin packs](#coin-packs)).
- We do not sell your data. The game has no analytics tool of our own.

## Information stored on your device

Your settings, mission and career progress, selected costume and theme, owned profile avatars,
and the details of your **10 best local runs** (score, device date, costume,
stage and best combo) stay on your device. The online leaderboard does
not send that list; when you join, only your best Arcade score is sent
([below](#leaderboard)). If you join, the game also stores your refresh
token, nickname selection, highest score awaiting submission and that
run's ticket on your device. Your first-launch leaderboard answer, whether
you have ever joined, and how many record reminders you have had and on
which day the last one came are kept on your device too; they are not sent
to the server. If you opened a wallet, the wallet account's session token
and a record of runs not yet sent are kept on your device too. The
progress of items you unlock by watching ads, your ad choice, the ad
settings last read from our server and how many end-of-run ads were shown
today are also on your device. Uninstalling the game or clearing app data
removes local records. For the server accounts, follow the
[deletion steps](#delete).

In versions offering Google-link reminders, the device keeps, per wallet
ID, the first UTC day seen, the first session label (not a sign-in token),
the number of offers shown, the reminder types already used and your
DON'T ASK AGAIN preference. This limits repeated reminders. These reminder
details are not sent to the server.

<a id="ads"></a>

## Ad removal through Google Play (in versions offering this feature)

One-time ad removal is purchased through Google Play. Google handles payment
and the purchase account; the game does not receive your card details.
To verify, restore and keep access offline, the game stores the signed
purchase record on your device: product, package, purchase token, order
number/time when present, and Google's signature. It checks ownership with
Google Play on launch and return to the app. This record is not sent to
Supabase or joined to your Coin wallet or leaderboard account. Linking your
wallet to Google in the game is not required; restoration uses the same
Play account. A successful Play query showing the entitlement is gone
removes the local record. Uninstalling or clearing app data also removes
it, but does not erase the Play purchase record or refund process. Without
network access, the last verified entitlement is kept. Ad removal covers
only interstitial ads between rounds; optional rewarded ads remain.

## Ads

The game shows ads through Google's AdMob service: at the end of a run
every few runs, and when you choose **WATCH AD** (REKLAM İZLE) to continue
with **ONE MORE LIFE?** (BİR CAN DAHA?) or to unlock some costumes.

- To show ads, measure them and prevent fraud, AdMob collects the
  following and shares it with Google: your device's advertising ID and
  app set ID; your IP address (which may be used to estimate your general
  location); your interactions in the app (launches, taps, video views);
  crash and performance information. The game does not ask for location
  permission.
- Google processes this data under its own policies:
  [Google Privacy Policy](https://policies.google.com/privacy) and
  [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites).
  We do not see this data; we receive only aggregate ad reports from
  Google.
- In the European Economic Area, the United Kingdom and Switzerland, the
  game asks for your consent with Google's consent form before the first
  ad. You can change your choice with **AD PRIVACY** (REKLAM TERCİHLERİ)
  in the settings.
- You can reset or delete your advertising ID in your Android settings.
- Ads are rated "Teen (T)" at most. The game is not marked as directed at
  children.
- At launch, and at most every 30 minutes while the game is open, the game
  reads from our server (Supabase, Sweden) whether ads are on and how often
  end-of-run ads appear. Nothing about you is sent with this request. As
  with any connection, the server sees your IP address and keeps it in its
  API request logs for one day.

In countries where Google's form is not shown (including Türkiye), the
game asks for your explicit consent to personalised ads at first launch,
on the **PERMISSIONS** (İZİNLER) page. The **PERSONALISED ADS**
(KİŞİSELLEŞTİRİLMİŞ REKLAM) box starts empty; ads are personalised only if
you tick it and select **CONTINUE** (DEVAM). If you leave it empty or go
back, ads are not personalised. You can still play. You can change or
withdraw your choice in Settings → **AD PRIVACY** (REKLAM TERCİHLERİ),
with the equal choices **ALLOW** (İZİN VER) and **DON'T ALLOW**
(İZİN VERME). In game versions before 0.5.2, the first question is also
asked on a separate **AD CONSENT** (REKLAM İZNİ) page with these two equal
choices.
Even for non-personalised ads, Google processes IP addresses, device
identifiers and diagnostics; this choice does not stop all data transfers.

<a id="leaderboard"></a>

## When you join the online leaderboard

You join the leaderboard with **JOIN** (KATIL) on the globe tab of the
**LEADERBOARDS** (REKORLAR) screen. From game version 0.5.2 there are two
more ways: ticking the **WORLD LEADERBOARD** (DÜNYA SIRALAMASI) box on the
first-launch **PERMISSIONS** (İZİNLER) page and selecting **CONTINUE**
(DEVAM), and selecting **JOIN** on the reminder shown after a new record.
The box starts empty; leaving it empty or going back means not joining.
When you join, the game connects to Supabase over HTTPS. Your account uses a randomly generated unique identifier.
Account creation and leaderboard participation require no real name,
email, phone number or location. Nicknames come from built-in word lists.

- Account and session information supports sign-in, session renewal and
  service security. Supabase may process your IP address and technical
  client information when you connect. The game does not derive your
  location from your IP address.
- The game sends scores for eligible Arcade runs completed after joining,
  a random run ID, the season, the number of hits and the run duration.
  Hit count and duration are used only for range checks; they are not
  written to the leaderboard database. From version 0.5.2, the best Arcade
  score on your device is also sent the moment you join, without hit count
  or duration.
- From version 0.5.2, the game gets a run ticket from the server at the
  start of each eligible Arcade run and sends the score with it. The server
  stores the ticket's random ID, the run's start time and day, and whether
  the ticket was used, linked to your account; it caps the score by the
  run's length. This is to prevent fake scores. Tickets are deleted after
  7 days.
- The server stores each account's best Arcade score, the times the score
  was achieved and last submitted, the run ID, season, Yumu number and
  nickname list selections and equipped profile avatar ID. Your ownership
  list and avatars you merely preview are not sent. Score submissions and
  leaderboard access are tied to the session.
- Other leaderboard participants may receive your nickname, Yumu number, equipped avatar,
  score, rank and the UTC day of the score. The leaderboard does not
  provide your account ID, session tokens or IP address to other players.
  The list may show the top 10 and up to 10 players in your own ranking group.

**STOP SHARING** (PAYLAŞIMI DURDUR) stops new score and profile (name/avatar) submissions. Use
**DELETE MY DATA** (VERİLERİMİ SİL) to remove the account and its score entry.

**Record reminder (from 0.5.2):** If you did not join at first launch, the
game asks at most once a day, after a new Arcade record, whether you want
to join the leaderboard. Nothing is sent to the server for this question;
how many times you were asked and the day of the last time are kept only
on your device. From the third reminder on, you can turn the question off
with the **DON'T ASK AGAIN** (BİR DAHA SORMA) box. Once you have joined,
no reminder comes, even if you leave later.

## Coin wallet

Coin is an in-game score: you earn it by playing and spend it on costumes
and themes, as well as profile avatars. From version 0.7.0,
[Coin packs](#coin-packs) may also be offered for real money to those who
want them; in earlier versions Coin cannot be bought. Coin cannot be cashed
out or passed to another player.

In versions offering profile avatars for Coin, the purchased avatar product
ID and Coin transaction are stored in the same wallet. The device may keep
an avatar selection awaiting wallet confirmation; the selection alone does
not grant ownership. Local avatars earned earlier or through ads are kept
separate.

The wallet is optional and opens only when you select **OPEN WALLET**
(CÜZDANI AÇ). A separate anonymous account, apart from the leaderboard, is
created for it; no name, email or phone number is asked for.

- While the wallet is open, the game sends the landings of each eligible
  run (their order, timing, and perfect, ring and rescue details), daily
  goal counters and Coin spending to the server. The server stores your
  balance, Coin movements, items bought with Coin, daily goals and the day
  you last used the wallet.
- We process this information to count Coin correctly, keep it safe and
  prevent abuse (for example, a daily earning cap). It is not shown to
  other players and not used for advertising.
- If a Google-link bonus is offered, the server records your wallet, a
  unique transaction record, the amount and time as a separate Coin movement
  to ensure it is paid only once per wallet. The wallet records' retention and deletion
  rules also apply to this movement.
- As with the leaderboard, Supabase may process your IP address and
  technical client information during a session.
- Runs played without internet wait on your device and are sent once you
  are connected.
- Joining the leaderboard does not open a wallet; deleting the wallet does
  not delete the leaderboard account.

<a id="coin-packs"></a>

## When you buy a Coin pack (may be offered from version 0.7.0)

Coin packs are sold only through Google Play. Google handles the payment; we
do not receive your card details. To buy a pack, your wallet must be linked
to a Google account, so that you can bring your Coin back if you change
phones.

- **Sent to Google Play:** When the payment screen opens, the game gives
  Google Play a digest (SHA-256) of your wallet account number; the number
  itself, your name or your email address is not sent. The digest confirms
  that the payment belongs to the right wallet. Google may also use it to
  detect irregular purchases.
- **Sent to our server:** After payment, the game sends the purchase token
  issued by Play, together with your wallet session, to our verification
  service at Supabase. The service asks Google about the order and gives the
  Coin only if Google confirms it. The token itself is not stored.
- **Stored order record:** a digest of the purchase token, the order number,
  product, amount of Coin, state (pending, paid, cancelled, refunded),
  whether it is a test order, the dates and your wallet account number. The
  purchase and any refund are also written to your Coin movements.
- **Refund checks:** A few times a day our server asks Google for the game's
  refunded orders and for the state of unfinished Coin orders. The refund
  list also covers ad removal; refunds that do not belong to Coin are not
  recorded. We do not use or store details such as billing region and price
  that Google's answer may contain.
- **Coin debt:** The Coin of a refunded pack is taken back. If you have spent
  some of it, the missing amount is kept in your wallet and deducted from
  Coin you later earn by playing. This is not a debt of money.

We process this information to deliver your Coin, handle refunds, prevent
fraudulent payments and keep a record of the purchase. It is not shown to
other players and not used for advertising.

## When you link your wallet to a Google account

Linking your wallet to a Google account is optional; you can play without
it. If you link it, you can bring your wallet back when you change phones
or reinstall the game. If you do not, the wallet is tied only to the
account on this device.

- You sign in to Google in your browser, on Google's own page. The game
  never sees your Google password and sends none of your game data to
  Google during this sign-in.
- During sign-in, Google gives our service provider Supabase your Google
  account ID, email address, name and a link to your profile picture. This
  information is stored on the same server as your wallet, in Supabase's
  identity system. Your device keeps only the session token and the
  account number.
- We process this information to find your wallet again on another device
  and to manage your account. It is not shown in the game, not added to
  the leaderboard and not given to other players; it is not used to email
  you or for advertising. Your leaderboard account is separate, and linking
  does not change it.
- For each device's session, Supabase may process your IP address and
  technical client information, as it does for the leaderboard.

If your Google account already has another wallet, the game shows the
balance of both wallets and asks which one to use. Balances are never
combined. The wallet you do not choose is not deleted at once but frozen:
it cannot be used, does not pass to another account and is deleted after
30 days, together with any Coin bought in it. If you keep the wallet on this device, your Google account details
and email address are removed from the other wallet. If you cancel,
nothing changes in either wallet.

Signing out of Google closes the session on that device only. The wallet
stays linked to your Google account so that you can bring it back later.
You can also remove this connection's access from your Google account;
that does not delete the information on the server. To delete it, follow
the [steps below](#delete).

## Purposes and international transfers

We process information to provide the services you choose (leaderboard,
Coin wallet, Google link), handle purchases and refunds, manage sessions, protect the service from abuse,
show ads and respond to data requests. We receive the information you
provide in a support request by email and use it to assess and respond to
your request.

Our service providers:

- **Supabase Inc.:** leaderboard, Coin wallet, verification of Coin packs,
  Google link and ad settings. The database is hosted in Stockholm, Sweden.
  The verification service for Coin packs may run in another Supabase region
  close to you; the order record is still stored in Sweden.
- **Google Play:** real-money purchases. Google processes payment data under
  its own policies.
- **Google (AdMob):** ads. Google may also process data in other countries,
  including the United States.

Data sent to these services from Türkiye is processed abroad. Leaderboard
and wallet data is sent only when you select **JOIN** (or tick the
leaderboard box and select **CONTINUE**) or **OPEN WALLET**;
ad data may be sent while the advertising service is used. Coin pack data is
sent only when you buy a pack. When the ad
settings are read, only the connection itself (your IP address) reaches
the server.

For processing conditions under Turkish law:

- Information needed to set up and provide the leaderboard, wallet and
  Google-link services you choose, and to deliver Coin you buy and handle its
  refund, is processed for entering into or
  performing a contract (KVKK Article 5(2)(c)).
- Service security, abuse prevention, logs and showing, measuring and
  securing non-personalised ads rely on legitimate interests, provided
  your fundamental rights and freedoms are not harmed
  (Article 5(2)(f)). Processing for non-personalised ads does not rely on
  explicit consent; Google's own policies also apply.
- Keeping the purchase record after the wallet is deleted relies on
  fulfilling legal obligations (Article 5(2)(ç)) and on establishing,
  exercising or protecting a right (Article 5(2)(e)).
- Personalised ads rely on your explicit consent (Article 5(1)). Where
  Google's form is not shown, consent is given with the box on
  **PERMISSIONS** (İZİNLER) at first launch or in Settings → **AD PRIVACY**
  (REKLAM TERCİHLERİ), and may be withdrawn there; where the form is
  shown, its choices apply.

The leaderboard and wallet screens explain storage in Sweden before
**JOIN**, the leaderboard box and **OPEN WALLET**; with these you give
your consent to the transfer. Where Google's form is not shown,
**PERMISSIONS** (İZİNLER) and **AD PRIVACY** (REKLAM TERCİHLERİ) also
explain processing of personalisation data abroad, including in the
United States.

<a id="retention-periods"></a>

## Retention

| Record | Retention and deletion |
| --- | --- |
| Leaderboard account, score and nickname | Until the account is deleted or the season closes. After the season closes, these records are deleted within 30 days. |
| Leaderboard run tickets (from 0.5.2) | Deleted 7 days after the run started; at once when the account is deleted. |
| Coin wallet: balance, Coin movements, items bought with Coin, run and daily goal records | Until you delete the wallet. A wallet not used at all for 12 months is deleted together with its account. A wallet holding a Coin pack bought with real money and not refunded is not deleted for being unused. |
| Coin pack orders (from 0.7.0) | Until the wallet is deleted. When it is, a short purchase record remains of the orders that gave Coin: a digest of the purchase token, the order number, product, amount of Coin, state, test marker and dates. It holds no wallet or Google account details; the order number can be matched to the order in Google Play. It is deleted 10 years after the purchase. |
| Wallet frozen in a Google conflict | 30 days; then deleted together with its account. |
| Sessions, refresh tokens and session IP / client information (for both accounts) | Linked to the account and may remain until account deletion. Account deletion includes the associated session records. |
| API request logs (including IP addresses) | One day. |
| Auth audit records (including IP addresses) | Not written to the project database. Kept only in the provider's log system; one hour. |
| Google link (Google account ID, email address, name, profile picture link) | Until the wallet account is deleted or the Google account is handed over to another wallet. On hand-over, this information is removed from the previous wallet account. |
| Ad data | Under Google's own retention rules ([Google Privacy Policy](https://policies.google.com/privacy)). |
| Database backups | The provider makes no automatic backups. Once a week, a backup is taken on the developer's own computer, on an encrypted disk; backups are kept for 4 weeks and then deleted. Deleted records therefore leave the backups within 4 weeks at the latest. Backups are used only to bring the service back after data loss and are not shared with anyone. |
| Deletion and support requests (email) | The email is deleted once the request is resolved. The date, Yumu number and outcome of the request are kept as a record. |

Coin movements are not kept as financial records and are deleted with the
wallet; only the short record of Coin packs above remains. If the plan or provider changes, these periods may
change; this policy is updated before such a change takes effect.

<a id="delete"></a>

## Deleting your data

**Leaderboard account, in the game:** On the globe tab of the **LEADERBOARDS** (REKORLAR)
screen, tap **DELETE MY DATA** (VERİLERİMİ SİL) and tap again to confirm. When deletion succeeds, the
anonymous account and its associated active score, nickname, run ticket
and session records are removed.

**Coin wallet, in the game:** In the settings, tap **DELETE MY WALLET**
(CÜZDANIMI SİL) and confirm with **SURE? DELETE** (EMİN MİSİN? SİL). Your
wallet, Coin, items bought with Coin, run records and wallet account
(together with any Google link) are deleted at once and for good. This
cannot be undone; your leaderboard account and records stay. Coin you bought
is lost too; deleting the wallet does not start a refund. If you bought a
Coin pack, only the short purchase record in the
[retention table](#retention-periods) remains.

To remove local records and settings, clear the app's data or uninstall
the game.

**Outside the game:** [Send a Yumu Drop data deletion request](mailto:yeetsgames45@gmail.com?subject=Yumu%20Drop%20data%20deletion).
We will inform you of the outcome by email. Do not email session tokens or
passwords.

- **Leaderboard account:** include your Yumu number. Other players can see
  Yumu numbers, nicknames and score entries, so those details alone do not
  establish ownership. Requests are therefore handled under this rule:
  - If the account has not connected to the server at all in the **7
    days** before the request, it is treated as no longer used on any
    device. The account and its associated score, nickname and session
    records are deleted within 30 days of the request.
  - If the account has connected in the last 7 days, it is still in use on
    a device. Deletion must then be done with **DELETE MY DATA** in the
    game on that device; the account is not deleted on request. If you can
    no longer reach that device, write to us and we will look for another
    way to verify your request together.
  - Accounts that never submitted a score have no Yumu number; they are
    deleted in the end-of-season cleanup.
- **Coin wallet linked to Google:** send the request from the email
  address of the Google account linked to the wallet. That address proves
  ownership; the wallet and its account are deleted within 30 days. The short
  purchase record remains as described above.
- **Coin wallet not linked to Google:** its ownership cannot be proven
  outside the game. You can delete the wallet in the game; if you can no
  longer reach your device, the wallet is deleted on its own after 12
  months without use.
- **Ad data:** you can reset or delete your advertising ID in your Android
  settings. For data Google keeps, use
  [Google's privacy tools](https://myaccount.google.com/data-and-privacy).

## Children and parents

Yumu Drop is for players aged 13 and over and is not marked as directed
at children. The game has no chat or free-text fields; nicknames come from
built-in lists. The leaderboard and the wallet are optional, use anonymous
accounts and do not ask for a real name, email, phone number or location.
Parents and legal guardians can send privacy questions or deletion
requests to the contact address above.

The game does not ask for your age or date of birth. In countries
where Google's form is not shown, personalisation is enabled only by your
explicit choice (the box on **PERMISSIONS**, or **ALLOW** (İZİN VER) in
the settings); otherwise non-personalised ads are shown. Where
the form is shown, Google's form choices apply.

## Your rights and requests

Where applicable, you can contact us to ask whether your data is processed,
request information about processing and transfers, ask for correction or
deletion, or object to processing. The [Turkish Personal Data Protection
Authority](https://www.kvkk.gov.tr/) explains the rights and application
routes under the KVKK. Where applicable, you may complain to the competent
data protection authority.

## Changes

When this policy changes, the "Last updated" date at the top of the page
is renewed. If the data sent to the server changes, the change is added to
this policy before the new game version is released.
