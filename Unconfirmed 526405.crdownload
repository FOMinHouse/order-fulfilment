/* FOM shared core — one definition of the things every FOM app has to agree on.
 *
 * The rules are explained in plain words in shared/RULES.md. This file is the same rules as code.
 * Edit ONLY shared/fom-core.js, then run `bash shared/sync.sh` to refresh each app's copy.
 * No dependencies, no build step: load with <script src="fom-core.js"> (gives window.FOM) or require()/import in Node.
 */
(function (root, factory) {
  if (typeof module === 'object' && module.exports) module.exports = factory();
  else root.FOM = factory();
})(typeof self !== 'undefined' ? self : this, function () {
  'use strict';
  const VERSION = '1.2.0';

  // ───────────────────────── Time ─────────────────────────
  // South Africa has no daylight saving, so SA time is always UTC+2. Never use the browser's own zone or
  // toISOString() for "today": before 02:00 that gives yesterday.
  const TZ = 'Africa/Johannesburg';
  const SAST_MS = 2 * 3600e3;
  const sastDate = iso => new Date(new Date(iso).getTime() + SAST_MS);          // read with getUTC* only
  const sastDayKey = iso => sastDate(iso).toISOString().slice(0, 10);           // 'YYYY-MM-DD' in SA time
  const todaySAST = (now = Date.now()) => sastDayKey(new Date(now).toISOString());
  const ageHours = (iso, now = Date.now()) => iso ? (now - new Date(iso).getTime()) / 36e5 : 0;
  const WEEK_STARTS = 'monday';                                                  // reporting weeks run Mon–Sun (the morning dashboard's online-orders week is Sun–Sat, by Musa's choice)
  // Working days are Mon–Fri. `holidays` is an optional Set/array of 'YYYY-MM-DD' (none applied by default).
  const hasDay = (holidays, key) => !!holidays && (holidays.has ? holidays.has(key) : holidays.indexOf(key) >= 0);
  const isWorkingDay = (dayKey, holidays) => {
    const dow = new Date(dayKey + 'T00:00:00Z').getUTCDay();
    return dow !== 0 && dow !== 6 && !hasDay(holidays, dayKey);
  };
  // End (23:59:59.999 SA time) of the Nth working day after the day `createdIso` falls on.
  function workingDayEnd(createdIso, days, holidays) {
    const d = sastDate(createdIso);
    let n = 0;
    while (n < days) { d.setUTCDate(d.getUTCDate() + 1); if (isWorkingDay(d.toISOString().slice(0, 10), holidays)) n++; }
    d.setUTCHours(23, 59, 59, 999);
    return new Date(d.getTime() - SAST_MS);
  }
  // Monday (SA time) of the week a moment falls in, as 'YYYY-MM-DD'.
  function weekStartKey(iso) {
    const d = sastDate(iso);
    d.setUTCDate(d.getUTCDate() - ((d.getUTCDay() + 6) % 7));
    return d.toISOString().slice(0, 10);
  }

  // ───────────────────────── Identifiers ─────────────────────────
  // SKU as stored and compared: trimmed, upper case, no spaces. Dashes and underscores are part of the SKU.
  const normalizeSku = s => String(s == null ? '' : s).trim().toUpperCase().replace(/\s+/g, '');
  // Looser key for matching scanned / typed SKUs against a list (ignores - and _). Never store this.
  const skuMatchKey = s => normalizeSku(s).replace(/[-_]/g, '');
  // Online order number: 'FOM' + digits. Accepts '#307000', 'fom 307000', '307000'.
  const normalizeOrderName = s => {
    const t = String(s == null ? '' : s).trim().toUpperCase().replace(/\s+/g, '').replace(/^#/, '');
    return t ? (t.startsWith('FOM') ? t : 'FOM' + t) : '';
  };
  const ORDER_NAME_RX = /^FOM\d{5,7}$/;
  const isOrderName = s => ORDER_NAME_RX.test(String(s || ''));
  // A waybill reference may carry a parcel suffix ('FOM336174-2'); this gives the order it belongs to.
  const orderOfReference = s => { const m = /FOM\d{5,7}/.exec(String(s || '').toUpperCase().replace(/\s+/g, '')); return m ? m[0] : ''; };
  const TRANSFER_RX = /\bTR-\d+\b/i;       // Cin7 stock transfer
  const INVOICE_RX = /\bINV-\d+\b/i;       // Cin7 invoice
  // Rows that are not merchandise (services, hardware, fees): never stock, never orderable, never counted as units.
  const NON_MERCH_SKU_RX = /^(curbon-offset|10001|GiftCard|Gift-card.*|R\d+-Personalisation|ShippingEconomyDomesticRoadFreight|ShippingFlatRate)$/i;
  const NON_MERCH_PRODUCT_RX = /^(Repairs?[:\s]|Zebra |RFD40|RFID |3yrs Zebra|Power Supply Brick|DC Cable For|Personalisation:|.*license fees)/i;
  const isNonMerch = (sku, product) => NON_MERCH_SKU_RX.test(String(sku || '')) || NON_MERCH_PRODUCT_RX.test(String(product || ''));

  // ───────────────────────── Money ─────────────────────────
  // On screen and in emails: 'R1 234,50' (SA convention). In CSV / Excel exports: plain 1234.50.
  const formatRand = n => {
    const v = Number(n);
    if (!isFinite(v)) return '';
    const [int, dec] = Math.abs(v).toFixed(2).split('.');
    return (v < 0 ? '-' : '') + 'R' + int.replace(/\B(?=(\d{3})+(?!\d))/g, ' ') + ',' + dec;
  };
  const exportAmount = n => (isFinite(Number(n)) ? Number(n).toFixed(2) : '');
  // Reads 'R1 234,50', '1,234.50', '1234.5', '(40.00)'. The last , or . followed by 1–2 digits is the decimal mark.
  function parseMoney(s) {
    if (typeof s === 'number') return isFinite(s) ? s : null;
    let t = String(s == null ? '' : s).replace(/[^\d.,()\-]/g, '');
    if (!/\d/.test(t)) return null;
    const neg = /^\(.*\)$/.test(t) || t.startsWith('-');
    t = t.replace(/[()\-]/g, '');
    const m = /[.,](\d{1,2})$/.exec(t);
    const whole = (m ? t.slice(0, m.index) : t).replace(/[.,]/g, '');
    const v = Number((whole || '0') + (m ? '.' + m[1] : ''));
    return isFinite(v) ? (neg ? -v : v) : null;
  }

  // ───────────────────────── Locations ─────────────────────────
  // THE MASTER IS THE LIVE TABLE public.ful_locations (edited on the fulfilment app's Stores tab).
  // This list is a snapshot of it (7 Dec 2026) for tools that cannot read the database, plus the other
  // spellings each system uses. `name` = Shopify location name, `short` = what we call it.
  // kind: hq | store | outlet (real store, never ships online orders) | non-store.
  const L = (name, short, city, province, kind, alias) => ({ name, short, city, province, kind, sourceable: kind === 'store', alias: new RegExp(alias, 'i') });
  const LOCATIONS = [
    L('FOM Online', 'HQ (Online)', 'Cape Town', 'WC', 'hq', '^hq\\b|fom\\s*online|\\bwarehouses?\\b|\\bDC\\b|richwood|richmond|paarden|milnerton'),
    L('FOM Access Park', 'Access Park', 'Cape Town', 'WC', 'outlet', 'access\\s*park'),
    L('FOM Atterbury', 'Atterbury', 'Pretoria', 'GP', 'outlet', 'atterbury|faerie\\s*glen'),
    L('FOM Ballito', 'Ballito', 'Dolphin Coast', 'NL', 'store', 'ballito'),
    L('FOM Bloemfontein', 'Bloemfontein', 'Bloemfontein', 'FS', 'store', 'bloem|northridge'),
    L('FOM Canal Walk', 'Canal Walk', 'Cape Town', 'WC', 'store', 'canal\\s*walk|century\\s*city'),
    L('FOM Castle Gate', 'Castle Gate', 'Pretoria', 'GP', 'store', 'castl?e?\\s*gate'),
    L('FOM Cavendish Square', 'Cavendish', 'Cape Town', 'WC', 'store', 'cavendish'),
    L('FOM Clearwater', 'Clearwater', 'Roodepoort', 'GP', 'store', 'clear\\s*water'),
    L('FOM Cresta', 'Cresta', 'Randburg', 'GP', 'store', 'cresta'),
    L('FOM Fourways Mall', 'Fourways', 'Sandton', 'GP', 'store', 'four\\s*ways'),
    L('FOM Garden Route', 'Garden Route', 'George', 'WC', 'store', 'garden\\s*route|g/\\s*route'),
    L('FOM Gateway', 'Gateway', 'uMhlanga', 'NL', 'store', 'gateway'),
    L('FOM Hazelwood Pretoria', 'Hazelwood', 'Pretoria', 'GP', 'store', 'hazelwood'),
    L('FOM Hermanus', 'Hermanus', 'Sandbaai', 'WC', 'store', 'hermanus'),
    L('FOM HYDEPARK', 'Hyde Park', 'Johannesburg', 'GP', 'store', 'hyde\\s*park'),
    L('FOM Ilanga Mall', 'Ilanga Mall', 'Mbombela', 'MP', 'store', 'ilanga'),
    L('FOM Kloof Street', 'Kloof Street', 'Cape Town', 'WC', 'store', '\\bkloof\\b'),
    L('FOM Laborie', 'Laborie', 'Paarl', 'WC', 'store', 'laborie'),
    L('FOM Mall of Africa', 'Mall of Africa', 'Midrand', 'GP', 'store', 'mall\\s+of\\s+africa|\\bMOA\\b'),
    L('FOM Mall of the North', 'Mall of the North', 'Polokwane', 'LP', 'store', 'mall\\s+of\\s+the\\s+north|\\bMOTN\\b'),
    L('FOM Menlyn', 'Menlyn', 'Pretoria', 'GP', 'store', 'menlyn'),
    L('FOM Mooirivier', 'Mooirivier', 'Potchefstroom', 'NW', 'store', 'mooi\\s*ri'),
    L('FOM Morningside', 'Morningside', 'Sandton', 'GP', 'store', 'morning\\s*side|m/\\s*side'),
    L('FOM Nicol Way', 'Nicol Way', 'Johannesburg', 'GP', 'store', 'nicol\\s*way'),
    L('FOM Rosebank', 'Rosebank', 'Johannesburg', 'GP', 'store', 'rosebank'),
    L('FOM Sandton City', 'Sandton City', 'Sandton', 'GP', 'store', 'sandton'),
    L('FOM Somerset', 'Somerset', 'Cape Town', 'WC', 'store', 'somerset'),
    L('FOM Stellenbosch', 'Stellenbosch', 'Stellenbosch', 'WC', 'store', 'stellenbosch|dorp\\s*st|\\bSTB\\b'),
    L('FOM The Pavilion', 'Pavilion', 'Westville', 'NL', 'store', 'pavilion'),
    L('FOM Tygervalley', 'Tygervalley', 'Cape Town', 'WC', 'store', 'tyger'),
    L('FOM V&A Waterfront', 'V&A Waterfront', 'Cape Town', 'WC', 'store', 'V\\s*&\\s*A|waterfront'),
    L('FOM Walmer Park', 'Walmer Park', 'Gqeberha', 'EC', 'store', 'walmer'),
    L('FOM Woodlands', 'Woodlands', 'Pretoria', 'GP', 'store', 'woodlands'),
    L('FOM Sample Sale HQ', 'Sample Sale HQ', 'Cape Town', 'WC', 'non-store', 'sample\\s*sale'),
    L('Marketing POP-UP Shop', 'Pop-up', null, 'WC', 'non-store', 'pop[\\s-]*up'),
    L('Shopify POS Test 1', 'POS Test 1', null, 'WC', 'non-store', 'pos\\s*test\\s*1'),
    L('Shopify POS Test 2', 'POS Test 2', null, 'WC', 'non-store', 'pos\\s*test\\s*2'),
  ];
  // Any spelling ('Canal Walk - CPT', 'FOM HYDEPARK', 'Dorp Street', 'northridge@…') → the location, or null.
  // Non-stores are tested first so 'Sample Sale HQ' is not read as HQ.
  const RESOLVE_ORDER = LOCATIONS.filter(l => l.kind === 'non-store').concat(LOCATIONS.filter(l => l.kind !== 'non-store' && l.kind !== 'hq'), LOCATIONS.filter(l => l.kind === 'hq'));
  function resolveLocation(text) {
    const t = String(text == null ? '' : text).trim();
    if (!t) return null;
    const exact = LOCATIONS.find(l => l.name.toLowerCase() === t.toLowerCase() || l.short.toLowerCase() === t.toLowerCase());
    return exact || RESOLVE_ORDER.find(l => l.alias.test(t)) || null;
  }
  const isHq = text => { const l = resolveLocation(text); return !!l && l.kind === 'hq'; };
  // Real shops (stores and outlets), by short name: for pick-lists
  const SHOPS = LOCATIONS.filter(l => l.kind === 'store' || l.kind === 'outlet').map(l => l.short);
  const shortName = text => { const l = resolveLocation(text); return l ? l.short : String(text || '').replace(/^FOM\s+/i, ''); };
  // Province codes follow Shopify (KwaZulu-Natal is 'NL'); always SHOW the label.
  const PROVINCES = { WC:'Western Cape', EC:'Eastern Cape', NC:'Northern Cape', FS:'Free State', GP:'Gauteng', NL:'KwaZulu-Natal', NW:'North West', MP:'Mpumalanga', LP:'Limpopo' };
  const normalizeProvince = s => { const t = String(s || '').trim().toUpperCase(); return t === 'KZN' || t === 'ZN' ? 'NL' : (PROVINCES[t] ? t : ''); };
  // Stock holds in Cin7 (not stock moved out of HQ)
  const isHoldLocation = name => /^X\s*-|^(Rejects|Shoot Stock)$/i.test(String(name || '').trim());

  // ───────────────────────── Stock ─────────────────────────
  // Available to promise = on hand − already reserved − safety buffer, never below zero.
  const SAFETY_STOCK = 0;   // no buffer today; raise here if stores keep saying "system says 1, shelf says 0"
  const availableToPromise = (onHand, reserved = 0, safety = SAFETY_STOCK) => Math.max(0, (Number(onHand) || 0) - (Number(reserved) || 0) - safety);
  const canSupply = (available, qty, safety = SAFETY_STOCK) => (Number(available) || 0) - safety >= qty;

  // ───────────────────────── Store sourcing ─────────────────────────
  // Which store should supply a short-picked item: only stores that may ship online orders and have enough,
  // closest to the customer first; a store that can also supply the order's other items wins if it is within
  // ~30 km of the closest (one parcel beats two). Without map positions: same town, same province, neighbours.
  const NUDGE_KM = 30;
  const PROV_NEAR = {
    WC:['WC','EC','NC','FS','NW','GP','NL','MP','LP'], EC:['EC','WC','NL','FS','NC','GP','NW','MP','LP'],
    NC:['NC','FS','WC','NW','EC','GP','NL','MP','LP'], FS:['FS','NC','NW','GP','NL','EC','WC','MP','LP'],
    NW:['NW','GP','FS','NC','LP','MP','NL','EC','WC'], GP:['GP','NW','MP','FS','LP','NL','NC','EC','WC'],
    NL:['NL','MP','FS','GP','EC','NW','LP','NC','WC'], MP:['MP','GP','LP','NL','NW','FS','NC','EC','WC'],
    LP:['LP','GP','MP','NW','NL','FS','NC','EC','WC'],
  };
  function km(a, b) {
    const R = 6371, rad = d => d * Math.PI / 180;
    const dLat = rad(b.lat - a.lat), dLng = rad(b.lng - a.lng);
    const x = Math.sin(dLat / 2) ** 2 + Math.cos(rad(a.lat)) * Math.cos(rad(b.lat)) * Math.sin(dLng / 2) ** 2;
    return 2 * R * Math.asin(Math.sqrt(x));
  }
  // locations: rows shaped like ful_locations. stockOf(sku, locationName) → units available.
  function rankStores({ locations, sku, qty, order, siblings = [], exclude = new Set(), stockOf, limit = 4 }) {
    const near = PROV_NEAR[order.province_code] || PROV_NEAR.WC;
    const city = String(order.city || '').toLowerCase().trim();
    const hasPos = order.lat != null && order.lng != null;
    return locations.filter(l => l.sourceable && !l.is_hq && !exclude.has(l.name) && canSupply(stockOf(sku, l.name), qty)).map(l => {
      const covers = siblings.filter(s => canSupply(stockOf(s.sku, l.name), s.qty)).length;
      const dist = hasPos && l.lat != null ? km(order, l) : null;
      let score;
      if (dist != null) score = dist - covers * NUDGE_KM;
      else {   // province order, expressed in "km" so it sorts after any store with a real distance
        score = (near.indexOf(l.province_code) < 0 ? 9 : near.indexOf(l.province_code)) * 500 + 5000;
        if (city && l.city && l.city.toLowerCase() === city) score -= 250;
        score -= covers * 150;
      }
      return { loc: l, score, qty: stockOf(sku, l.name), covers, km: dist };
    }).sort((a, b) => a.score - b.score || b.qty - a.qty).slice(0, limit);
  }

  // ───────────────────────── Statuses ─────────────────────────
  // ful_attempts.status. NOTE: 'sent' means the parcel was COLLECTED. It never means "email sent" —
  // emails are tracked by the *_mail_at timestamps.
  const ATTEMPT_STATUS = { wait:'Waiting', ok:'Has stock', bad:'No stock', hold:'On hold', sent:'Collected', released:'Released', noreply:'No reply' };
  const LINE_STATE = { open:'Open', hq_found:'Found at HQ', refund:'Refund', cancelled:'Cancelled' };
  // Where a short-picked line is in its journey. Every app, agent and report uses these keys and labels.
  const STAGES = {
    hq_check:            'Warehouse rechecking',
    needs_store:         'Needs a store',
    find_another_store:  'Find another store',
    stock_check_to_send: 'Stock check to send',
    waiting_for_store:   'Waiting for store',
    book_collection:     'Book collection',
    awaiting_aramex:     'Awaiting Aramex',
    on_hold:             'On hold',
    collected:           'Collected',
    found_at_hq:         'Found at HQ',
    refund:              'Refund',
    cancelled:           'Cancelled',
  };
  const ACTIVE_STAGES = ['hq_check', 'needs_store', 'find_another_store', 'stock_check_to_send', 'waiting_for_store', 'book_collection', 'awaiting_aramex', 'on_hold'];
  // line: a ful_lines row; att: its NEWEST ful_attempts row (or null).
  function stageKey(line, att) {
    if (line.state === 'refund') return 'refund';
    if (line.state === 'cancelled') return 'cancelled';
    if (line.state === 'hq_found') return 'found_at_hq';
    if (!att) return line.hq_check === 'pending' ? 'hq_check' : 'needs_store';
    if (att.status === 'bad' || att.status === 'noreply' || att.status === 'released') return 'find_another_store';
    if (att.status === 'wait') return att.stock_mail_at ? 'waiting_for_store' : 'stock_check_to_send';
    if (att.status === 'ok') return att.collect_mail_at ? 'awaiting_aramex' : 'book_collection';
    if (att.status === 'hold') return 'on_hold';
    return 'collected';
  }
  const STOCK_REQUEST_STATUS = { awaiting:'Awaiting Transfer', transferred:'Transferred', reconciled:'Reconciled' };
  const VARIANCE_STATUS = { match:'Match', short:'Short', over:'Over', missing:'Missing', extra:'Extra' };
  const SHORT_PICK_CAUSE = { notfound:'Not found', over:'Over-picked', nostock:'No stock', writeoff:'Written off', taken:'Taken', nodata:'No data' };
  const STAFF_ORDER_TYPE = { allowance:'Staff Allowance', discount:'Staff Discount' };
  // Exactly one of these; any detail goes in the ledger's note column, never in the status.
  const POP_STATUS = ['PAID - update sale', 'Awaiting POP', 'Amount mismatch', 'Deduction - no POP', 'POP with no matching confirmation', 'Needs a manual look'];
  // Scrubbill's red / orange / green is the ADDRESS CHECK result, not age or urgency.
  const SCRUBBILL_ADDRESS = { R:'Address failed', O:'Address needs checking', G:'Address OK' };

  // ───────────────────────── Ageing and service levels ─────────────────────────
  const AGE = {
    STORE_REPLY_LATE_H: 4,      // store has not answered a stock check → chase or ask another store
    HQ_RECHECK_LATE_H: 4,       // warehouse has not answered a recheck
    COLLECT_LATE_H: 20,         // collection mail sent, parcel not yet collected → chase
    LINE_WARN_H: 20,            // amber on any open line
    LINE_CRIT_H: 48,            // red on any open line; also refund not done
    OLD_LINE_DAYS: 14,          // older than this = stale, reported separately
    REFUND_KEEP_DAYS: 7,
    STOCK_REQUEST_WARN_DAYS: 3,
    STOCK_REQUEST_CRIT_DAYS: 14,
    HQ_COVER_LOW_WEEKS: 2, HQ_COVER_HIGH_WEEKS: 26, STORE_COVER_LOW_WEEKS: 4,
    VELOCITY_SLOW_DAYS: 30, VELOCITY_DEAD_DAYS: 90,
  };
  const ageLevel = (hours, warn = AGE.LINE_WARN_H, crit = AGE.LINE_CRIT_H) => hours >= crit ? 'crit' : hours >= warn ? 'warn' : 'plain';
  const stockRequestLevel = days => days > AGE.STOCK_REQUEST_CRIT_DAYS ? 'crit' : days > AGE.STOCK_REQUEST_WARN_DAYS ? 'warn' : 'plain';
  // Online orders: out within 2 working days; day 3 is a buffer; target 90%. First parcel manifested stops the clock.
  const SLA = { WORKING_DAYS: 2, BUFFER_DAYS: 3, TARGET_PCT: 90 };
  const slaDueEnd = (createdIso, days = SLA.WORKING_DAYS, holidays) => workingDayEnd(createdIso, days, holidays);
  function slaStage(order, now = Date.now(), holidays) {
    const d2 = slaDueEnd(order.created_at, SLA.WORKING_DAYS, holidays), d3 = slaDueEnd(order.created_at, SLA.BUFFER_DAYS, holidays);
    if (order.first_fulfilled_at) { const t = new Date(order.first_fulfilled_at); return t <= d2 ? 'met' : t <= d3 ? 'buf' : 'late3'; }
    return now <= d2.getTime() ? 'open' : now <= d3.getTime() ? 'bufopen' : 'over3';
  }

  // ───────────────────────── Courier (Aramex) ─────────────────────────
  const COURIER = {
    SERVICE_DEFAULT: 'ONP',
    SERVICES: { PEC:'Economy (PEC)', ONP:'Overnight (ONP)', PEX:'Road express (PEX)' },
    ACCOUNTS: { FOM250:'Door to door (customers, store collections)', FOMIBT2:'Store transfers (IBT)' },
    HQ_SENDER: 'FOM WAREHOUSE RICHMOND',
    PARCELS: {
      flyer:     { label:'Flyer bag',  weight:1, length:40, width:30, height:5 },
      shoe:      { label:'Shoe box',   weight:2, length:36, width:24, height:14 },
      box:       { label:'Medium box', weight:4, length:45, width:35, height:25 },
      store_box: { label:'Store collection box', weight:3, length:35, width:34, height:51 },   // default for store collections
    },
    STORE_COLLECTION_PARCEL: 'store_box',
    READY_EARLIEST: '10:00', CLOSING: '17:00', CUTOFF_HOUR: 15,   // booked after 15:00 → next working day
  };
  // When a collection booked now will happen. Returns { date:'YYYY-MM-DD', ready:'HH:MM', today:boolean }.
  function collectionSlot(now = Date.now(), holidays) {
    const d = sastDate(new Date(now).toISOString());
    const todayKey = d.toISOString().slice(0, 10);
    const hhmm = d.toISOString().slice(11, 16);
    let key = todayKey;
    const move = () => { d.setUTCDate(d.getUTCDate() + 1); key = d.toISOString().slice(0, 10); };
    if (!isWorkingDay(key, holidays) || d.getUTCHours() >= COURIER.CUTOFF_HOUR) move();
    while (!isWorkingDay(key, holidays)) move();
    const today = key === todayKey;
    return { date: key, ready: today && hhmm > COURIER.READY_EARLIEST ? hhmm : COURIER.READY_EARLIEST, today };
  }

  // ───────────────────────── Staff purchases ─────────────────────────
  const STAFF = { DISCOUNT_RATE: 0.40, MAX_LINE_QTY: 20, POP_OVERDUE_DAYS: 7 };

  return {
    VERSION,
    TZ, SAST_MS, sastDate, sastDayKey, todaySAST, ageHours, WEEK_STARTS, weekStartKey, isWorkingDay, workingDayEnd,
    normalizeSku, skuMatchKey, normalizeOrderName, ORDER_NAME_RX, isOrderName, orderOfReference, TRANSFER_RX, INVOICE_RX, NON_MERCH_SKU_RX, NON_MERCH_PRODUCT_RX, isNonMerch,
    formatRand, exportAmount, parseMoney,
    LOCATIONS, SHOPS, resolveLocation, isHq, shortName, PROVINCES, normalizeProvince, isHoldLocation,
    SAFETY_STOCK, availableToPromise, canSupply,
    NUDGE_KM, PROV_NEAR, km, rankStores,
    ATTEMPT_STATUS, LINE_STATE, STAGES, ACTIVE_STAGES, stageKey,
    STOCK_REQUEST_STATUS, VARIANCE_STATUS, SHORT_PICK_CAUSE, STAFF_ORDER_TYPE, POP_STATUS, SCRUBBILL_ADDRESS,
    AGE, ageLevel, stockRequestLevel, SLA, slaDueEnd, slaStage,
    COURIER, collectionSlot, STAFF,
  };
});
