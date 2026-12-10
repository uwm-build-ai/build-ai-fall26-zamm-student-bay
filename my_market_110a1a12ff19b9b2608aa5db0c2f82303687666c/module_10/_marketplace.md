# 🛒 The Marketplace

One market for the whole class: every listing anyone posts, in the
course's database — and every trader, worked out from them. Your page brings it in with one line —
`[The marketplace](_marketplace.md)` `{: .import }` — and gets its two
classes, their states and their verbs. Nobody copies it: there is one.

[the marketplace](supabase://shelter)
{: .database #market unlisted="a4d8afb272f7" live="true" }

```python
START = {"dollars": 1000, "minutes": 120, "energy": 10, "knowledge": 0}
LEARNED = 1   # 🧠 every trade teaches both sides: knowledge +1 each, whatever its unit
SHARE = 20    # 🧠 a trade in knowledge copies it: the seller +20%, the buyer the other 80%

# 🤖 The zims: artificial traders, so the market is never empty. They post;
# they never take.
ZIMS = [
    dict(by="zim_chef", side="offer", what="Pasta night", description="**Dinner for four**, I cook.\n\n- fresh pasta, made that afternoon\n- you bring the dessert", when="Fri", price=8, unit="dollars"),
    dict(by="zim_chef", side="request", what="Taste testers", description="Two people, ten minutes", when="Thu", price=10, unit="minutes"),
    dict(by="zim_tutor", side="offer", what="Loops in 30 min", description="`for`, `while`, and **when to stop**.\n\nBring the loop that never ends.", when="Mon", price=100, unit="knowledge"),
    dict(by="zim_tutor", side="request", what="A bug to explain", description="Bring me your strangest error", when="Tue", price=2, unit="energy"),
    dict(by="zim_coach", side="offer", what="Morning run", description="Two miles, easy pace", when="Wed", price=3, unit="energy"),
    dict(by="zim_coach", side="request", what="A playlist", description="Ten songs to run to", when="Wed", price=15, unit="minutes"),
    dict(by="zim_artist", side="offer", what="A logo sketch", description="Three ideas, pencil", when="Thu", price=12, unit="dollars"),
    dict(by="zim_artist", side="request", what="Feedback on a poster", description="What you see first, what you miss", when="Fri", price=100, unit="knowledge"),
]


def move(side, unit, price, poster, taker, login, wallet=""):
    """💱 What one taken listing does to one trader's wallet, in one unit
    (the listing's own, unless another is named). Every price is in dollars,
    and its countervalue is the same number in the listing's unit: 3 energy
    is $3. The buyer — who takes an offer, or who posted a request — pays
    the dollars and receives the unit; the seller the other way round.
    Knowledge is never lost, it is copied: the buyer +80%, the seller +20%."""
    wallet = wallet or unit
    if not taker or login not in (poster, taker):
        return 0
    buyer = taker if side == "offer" else poster
    if wallet == "dollars":
        return -price if login == buyer else price
    if wallet != unit:
        return 0
    if unit == "knowledge":
        seller_gets = (price * SHARE + 50) // 100
        return price - seller_gets if login == buyer else seller_gets
    return price if login == buyer else -price


class Listing(Object, read="all", write="own"):
    """🏷️ One thing offered or asked for, priced in one unit."""
    side = Attr(str, "offer", enum=["offer", "request"])
    what = Attr(str)
    description = Attr(str, lines=6, hint="markdown, several lines — your ad")
    when = Attr(str)
    price = Attr(int, 100, hint="in dollars; the same number in its unit: 3 energy is $3")
    unit = Attr(str, "knowledge", enum=["dollars", "minutes", "energy", "knowledge"])
    by = Attr(str, column="_owner")
    taken_by = Attr(str, ro=True)
    stage = State("open::🟢", "taken:amber:🤝", "retired:gray:🗄")

    def _posted_by_me(self):
        """its poster"""
        return bool(self.me()) and self.by == self.me()

    def _not_mine(self):
        """anyone signed in, but its poster"""
        return bool(self.me()) and self.by != self.me()

    def _taken_by_me(self):
        """its taker"""
        return bool(self.me()) and self.taken_by == self.me()

    @transition("open", "taken", guard=_not_mine)
    def take(self):
        """🤝 Take it — anyone signed in, but its poster."""
        self.taken_by = self.me()

    @transition("taken", "open", guard=_taken_by_me)
    def release(self):
        """↩️ Give it back — its taker only: the deal is off."""
        self.taken_by = ""

    @transition("taken", "retired", guard=_taken_by_me)
    def retire(self):
        """🗄 Done — its taker only, once taken: off the market, the trade kept."""

    @transition("open", guard=_posted_by_me)
    def delete(self):
        """🗑 Delete — its poster only, while nobody has taken it."""
        super().delete()


def gain(l, login, unit):
    """⚖️ The law, for one trade and one trader in one unit: what the taken listing moves —
    its dollars always, its unit when it is this one — and, in knowledge, what it taught both sides."""
    if not l.taken_by or login not in (l.by, l.taken_by):
        return 0
    n = move(l.side, l.unit, int(l.price or 0), l.by, l.taken_by, login, unit)
    return n + LEARNED if unit == "knowledge" else n


def balance(login, unit):
    """💼 One trader's balance in one unit: the start, plus what every taken (or retired, once taken) listing gains them."""
    return START[unit] + sum(gain(l, login, unit) for l in Listing.all())


_RACE = {"sig": None, "after": {}}


def replay(unit="knowledge", want=None):
    """🕘 The listings are the market's log: the table stamps every change (_changed_at). Replayed in
    that order under the same law, every trader's balance after each of their trades — {(login, at): n}.
    Worked out once per state of the market, not once per question: the race asks it a hundred times.
    A new state shows in the sizes of the log and of the race, or in a moment never seen (a take, a
    retire, an edit: the table stamps them all)."""
    sig = (unit, Dataset("market_listing").count, Dataset("race_steps").count)
    if sig != _RACE["sig"] or (want is not None and want not in _RACE["after"]):
        log = Dataset("market_listing")
        when = dict(zip([str(i) for i in log.values("id")], [str(a) for a in log.values("_changed_at")]))
        held, after = {}, {}
        for l in sorted([l for l in Listing.all() if l.taken_by], key=lambda l: when.get(str(l.id), "")):
            at = when.get(str(l.id), "")
            for who in (l.by, l.taken_by):
                held[who] = held.get(who, START[unit]) + gain(l, who, unit)
                after[(who, at)] = held[who]
        _RACE["sig"], _RACE["after"] = sig, after
    return _RACE["after"]
```
{: .model source="market" }

```sql
SELECT DISTINCT login FROM (SELECT [by] AS login FROM Listing UNION ALL SELECT taken_by AS login FROM Listing) WHERE login > ''
```
{: .query bind="Listing" #trader_logins }

```sql
SELECT 'dollars' AS unit UNION ALL SELECT 'minutes' AS unit UNION ALL SELECT 'energy' AS unit UNION ALL SELECT 'knowledge' AS unit
```
{: .query bind="Listing" #my_wallet }

```python
class Trader(Object, source="trader_logins"):
    """🧑‍💼 One trader of the class marketplace: a login found on a listing, as its poster or its taker."""
    login = Attr(str)

    @property
    def dollars(self):
        """💵 dollars in the wallet"""
        return balance(self.login, "dollars")

    @property
    def minutes(self):
        """⏱ minutes in the wallet"""
        return balance(self.login, "minutes")

    @property
    def energy(self):
        """⚡ energy in the wallet"""
        return balance(self.login, "energy")

    @property
    def knowledge(self):
        """🧠 knowledge in the wallet — it only grows"""
        return balance(self.login, "knowledge")

    @property
    def trades(self):
        """🤝 listings taken, as poster or taker"""
        return len([l for l in Listing.all() if l.taken_by and self.login in (l.by, l.taken_by)])

    def open_app(self):
        """🚀 Their shipped app, in a new tab — admire their work."""
        self.open_ship("my_market", self.login)


class Wallet(Object, source="my_wallet"):
    """💼 My wallet: one row per unit, what I hold in it — worked out from the listings taken."""
    unit = Attr(str)

    @property
    def amount(self):
        """what I hold in this unit"""
        return balance(self.me(), self.unit)
```
{: .model }

```sql
SELECT TOP 5 login, COUNT(*) AS n FROM (SELECT _owner AS login FROM market_listing WHERE taken_by > '' UNION ALL SELECT taken_by AS login FROM market_listing WHERE taken_by > '') GROUP BY login ORDER BY n DESC
```
{: .query bind="market_listing" #busiest }

```sql
SELECT t.at, t.login FROM (SELECT _changed_at AS at, _owner AS login FROM market_listing WHERE taken_by > '' UNION ALL SELECT _changed_at AS at, taken_by AS login FROM market_listing WHERE taken_by > '') AS t JOIN busiest AS b ON t.login = b.login ORDER BY t.at
```
{: .query bind="market_listing, busiest" #race_steps }

```python
class Step(Object, source="race_steps"):
    """🏁 One of the five busiest traders, right after one of their trades — the log replayed."""
    at = Attr(str)
    login = Attr(str)

    @property
    def moment(self):
        """the moment, on Milwaukee's clock"""
        a = str(self.at)                      # 2026-12-03T17:20:00+00:00, the table's UTC
        if len(a) < 16:
            return a
        mo, d, m = int(a[5:7]), int(a[8:10]), int(a[11:13]) * 60 + int(a[14:16]) - 6 * 60
        if m < 0:                             # before 6 a.m. UTC: still yesterday in Milwaukee
            m, d = m + 24 * 60, d - 1
            if d == 0:
                mo = mo - 1 or 12
                d = [31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31][mo - 1]
        return "%02d-%02d %02d:%02d" % (mo, d, m // 60, m % 60)

    @property
    def knowledge(self):
        """🧠 what they know by then"""
        key = (self.login, str(self.at))
        return replay(want=key).get(key, START["knowledge"])
```
{: .model }

## 🏷️ The listings

Everyone's, live. Pick one: the form shows it, and its verbs — 🤝 take,
↩️ give back, 🗄 retire — each one says who may press it. Your own lines
carry your GitHub name in `by`: you type in yours; another's — a
classmate's, a zim's — reads only, and its verbs are all you press.

[The listings](#)
{: .datagrid source="Listing" #market_list columns="what, side, when, price, unit, by, taken_by, stage" height="260" }

[One listing](#)
{: .form master="market_list" #market_form title="🏷️ One listing — pick it in the list" }

{= market_list.row.description }
{: #market_ad }

## 🧑‍💼 The traders

Nobody signs up: a trader is any name on a listing, as its poster or its
taker — a question asked of the listings, not a table. The wallet is
worked out from the listings taken; nobody types a balance. Every price
is in dollars, and the same number in its unit: 3 energy is $3. The buyer
pays the dollars and gets the unit; the seller the other way round, so
dollars, minutes and energy only change hands. Knowledge grows: every
trade teaches both sides 🧠 +1, and a trade in knowledge copies it, the
buyer +80%, the seller +20%. The most knowledge first. Below, your own
wallet — one bar per unit. A trader is an answer, not a record: nothing
to add or delete here. Their ⋯ opens 🚀 their shipped app, in a new tab.

[The traders](#)
{: .datagrid source="Trader" #market_traders columns="login, knowledge, trades, dollars, minutes, energy" sort="-knowledge" databars="knowledge, trades" height="200" }

[💼 My wallet](#)
{: .chart source="Wallet" type="bar" x="unit" y="amount" height="200" #market_wallet }

## 🤖 The zims

Artificial traders — a chef, a tutor, a coach, an artist — each with one
offer and one request, so the market is never empty and the first
learner has something to take. Zims post; they never take. Once per
class: a second press finds them there and does nothing.

[🤖 Bring the zims](#)
{: .button #bring_zims }
```python
if not [l for l in Listing.all() if str(l.by or "").startswith("zim_")]:
    for z in ZIMS:
        Listing(**z)
    Dataset("market_listing").save()
```
{: .onclick }

## 🗺 The classes, drawn
{: .accordion #market_diagram }

[the marketplace, drawn](#)
{: .diagram scope="Listing,Trader,Wallet,Step" }

## 🧪 The marketplace's own proof
{: .accordion #market_proofs }

```gherkin
Feature: The marketplace keeps its word
  Scenario: A listing has Module 09's columns, and three states
    Given a listing
    :::python
    self.fields: list = [f.n for f in Listing._lc_fields] if hasattr(Listing, "_lc_fields") else []
    :::
    Then it keeps what Module 09 named
    :::python
    for c in ("side", "what", "description", "when", "price", "unit", "by", "taken_by"):
        assert c in self.fields, c + " is missing"
    :::

  Scenario: The buyer pays dollars and gets the unit; knowledge is copied, 80% and 20%
    Given an offer of 10 dollars by ana, taken by bo
    :::python
    self.ana: int = move("offer", "dollars", 10, "ana", "bo", "ana")
    self.bo: int = move("offer", "dollars", 10, "ana", "bo", "bo")
    :::
    Then the seller gains and the buyer pays
    :::python
    assert (self.ana, self.bo) == (10, -10), (self.ana, self.bo)
    assert move("offer", "energy", 3, "ana", "bo", "bo") == 3, "a morning run: its buyer gets 3 energy"
    assert move("offer", "energy", 3, "ana", "bo", "bo", "dollars") == -3, "...and pays $3"
    assert move("offer", "energy", 3, "ana", "bo", "ana", "energy") == -3, "its seller spends the energy"
    assert move("request", "minutes", 30, "ana", "bo", "ana") == 30, "a request: its poster is the buyer, the minutes are hers"
    assert move("request", "minutes", 30, "ana", "bo", "ana", "dollars") == -30, "...and she pays"
    assert move("offer", "knowledge", 100, "ana", "bo", "bo") == 80, "knowledge: the buyer gets 80%"
    assert move("offer", "knowledge", 100, "ana", "bo", "ana") == 20, "knowledge: the seller keeps hers, and 20% more"
    assert move("offer", "knowledge", 100, "ana", "bo", "bo", "dollars") == -100, "knowledge has a price too"
    assert move("offer", "knowledge", 3, "ana", "bo", "bo") + move("offer", "knowledge", 3, "ana", "bo", "ana") == 3, "the class gains the price, no more"
    assert move("offer", "dollars", 10, "ana", "", "ana") == 0, "an open listing moves nothing"
    assert move("offer", "dollars", 10, "ana", "bo", "cy") == 0, "a stranger's wallet stays still"
    :::

  Scenario: Dollars, minutes and energy change hands; knowledge grows
    Given the traders and the trades
    :::python
    self.traders: list = Trader.all()
    self.trades: list = [l for l in Listing.all() if l.taken_by]
    :::
    When I add up every wallet
    :::python
    self.total: dict = {u: sum(getattr(t, u) for t in self.traders) for u in START}
    :::
    Then the class holds what it started with, and knowledge on top
    :::python
    for u in ("dollars", "minutes", "energy"):
        assert self.total[u] == START[u] * len(self.traders), u + " appeared or vanished: " + str(self.total[u])
    taught: int = sum(2 * LEARNED + (int(l.price or 0) if l.unit == "knowledge" else 0) for l in self.trades)
    assert self.total["knowledge"] == taught, "knowledge: " + str(self.total["knowledge"]) + ", the trades taught " + str(taught)
    :::
```
{: .feature #market_proof visible="true" status="pending" tags="class, state, method" }
