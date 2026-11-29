<template>
  <v-container class="leaderboard-page">
    <h1>Workout Challenge</h1>
    <p class="sub">Aimee vs Alyssa &middot; Weeks run Monday&ndash;Sunday</p>

    <!-- Current week head-to-head -->
    <v-card class="mb-4" outlined>
      <v-card-title>{{ weekLabel(currentWeekKey) }} (this week)</v-card-title>
      <v-card-text>
        <v-row>
          <v-col
            v-for="player in players"
            :key="player.id"
            cols="6"
            class="text-center"
          >
            <div class="player-name">{{ player.name }}</div>
            <div class="player-big">{{ weekMinutes[player.id] }} / 120 min</div>
            <div class="player-pts">
              {{ pointsFor(weekMinutes[player.id]) }} points this week
            </div>
            <v-progress-linear
              :value="Math.min(100, (weekMinutes[player.id] / 120) * 100)"
              color="success"
              height="8"
              rounded
              class="mt-2"
            />
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>

    <!-- Log form -->
    <h2>Log a workout</h2>
    <v-card class="mb-4" outlined>
      <v-card-text>
        <v-form @submit.prevent="logWorkout">
          <v-select
            v-model="form.who"
            :items="players"
            item-text="name"
            item-value="id"
            label="Who"
          />
          <v-row>
            <v-col cols="6">
              <v-text-field
                v-model="form.date"
                label="Date"
                type="date"
                required
              />
            </v-col>
            <v-col cols="6">
              <v-text-field
                v-model.number="form.minutes"
                label="Minutes"
                type="number"
                min="1"
                max="600"
                placeholder="e.g. 30"
                required
              />
            </v-col>
          </v-row>
          <v-text-field
            v-model="form.note"
            label="Note (optional)"
            placeholder="e.g. walk, yoga, strength"
          />
          <p class="rules">
            Every minute counts toward the weekly total. Hit 120 minutes
            in a week for 8 points, then +1 point for every extra
            15 minutes.
          </p>
          <v-btn color="primary" type="submit">Log workout</v-btn>
        </v-form>
      </v-card-text>
    </v-card>

    <!-- This week's entries -->
    <h2>This week's workouts</h2>
    <v-card class="mb-4" outlined>
      <v-card-text>
        <p v-if="!weekEntries.length" class="empty">
          No workouts logged yet this week.
        </p>
        <v-list v-else dense>
          <v-list-item
            v-for="entry in weekEntries"
            :key="entry.id"
          >
            <v-list-item-content>
              <v-list-item-title>
                <strong>{{ playerName(entry.player) }}</strong>
                &middot; {{ prettyDate(entry.date) }}
                &middot; {{ entry.minutes }} min
              </v-list-item-title>
              <v-list-item-subtitle v-if="entry.note">
                {{ entry.note }}
              </v-list-item-subtitle>
            </v-list-item-content>
            <v-list-item-action>
              <v-btn small text color="error" @click="deleteEntry(entry.id)">
                Delete
              </v-btn>
            </v-list-item-action>
          </v-list-item>
        </v-list>
      </v-card-text>
    </v-card>

    <!-- Monthly leaderboard -->
    <h2>Monthly leaderboard</h2>
    <v-card class="mb-4" outlined>
      <v-card-title>{{ segmentLabel(currentSegmentIndex) }}</v-card-title>
      <v-card-text v-if="!segmentStarted" class="rules">
        Starts Monday, November 30 &mdash; the first 4-week month.
      </v-card-text>
      <v-simple-table>
        <template v-slot:default>
          <thead>
            <tr>
              <th></th>
              <th>Points</th>
              <th>Weeks won</th>
              <th>Workouts</th>
              <th>Minutes</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, i) in monthlyRows" :key="row.id">
              <td>{{ i + 1 }}. {{ row.name }}</td>
              <td><strong>{{ row.points }}</strong></td>
              <td>{{ row.weeksWon }}</td>
              <td>{{ row.workouts }}</td>
              <td>{{ row.minutes }}</td>
            </tr>
          </tbody>
        </template>
      </v-simple-table>
    </v-card>

    <!-- Past months -->
    <h2>Past months</h2>
    <v-card class="mb-4" outlined>
      <v-card-text>
        <p v-if="!pastSegments.length" class="empty">No completed months yet.</p>
        <div v-else>
          <div
            v-for="seg in pastSegments"
            :key="seg.key"
            class="weekline"
          >
            {{ seg.label }}: Aimee {{ seg.aimeePts }} pts
            &mdash; Alyssa {{ seg.alyssaPts }} pts
            <span v-if="seg.aimeePts > seg.alyssaPts" class="winner">
              &mdash; Aimee won
            </span>
            <span v-else-if="seg.alyssaPts > seg.aimeePts" class="winner">
              &mdash; Alyssa won
            </span>
            <span v-else>&mdash; tied</span>
          </div>
        </div>
      </v-card-text>
    </v-card>

    <p class="rules">
      <strong>Scoring:</strong> 120 minutes in a week = 8 points, +1 point
      for every extra 15 minutes. Under 120 minutes = 0 points. Weeks run
      Monday&ndash;Sunday. Months are 4-week segments starting Monday,
      Nov 30, 2026 &mdash; 13 in a year. Challenge starts Monday,
      Nov 30, 2026.
    </p>
  </v-container>
</template>

<script>
import { initializeApp } from 'firebase/app';
import { getDatabase, ref, onValue, set } from 'firebase/database';

var STORAGE_KEY = 'workout-challenge-v1';

// Paste your Firebase web app config here (from the Firebase console:
// Project settings -> Your apps -> Web app). These values are meant to
// live in client-side code — the security lives in your Realtime
// Database rules, not in this config. Until you paste a real config,
// the page falls back to saving in this browser only.
var FIREBASE_CONFIG = {
  apiKey: "AIzaSyCBLh0wkSzEVy0q09XW8oJeXSf3DETblKs",
  authDomain: "workout-leaderboard-4dce3.firebaseapp.com",
  databaseURL: "https://workout-leaderboard-4dce3-default-rtdb.firebaseio.com",
  projectId: "workout-leaderboard-4dce3",
  storageBucket: "workout-leaderboard-4dce3.firebasestorage.app",
  messagingSenderId: "558114927980",
  appId: "1:558114927980:web:0c2dbde91cb647de15af49"
};

var FIREBASE_CONFIGURED = FIREBASE_CONFIG.apiKey !== 'YOUR_API_KEY';
var dbRef = null;
if (FIREBASE_CONFIGURED) {
  var firebaseApp = initializeApp(FIREBASE_CONFIG);
  dbRef = ref(getDatabase(firebaseApp), 'workout-challenge/entries');
}

// Realtime Database stores arrays as objects with numeric keys, and
// hands back an object (not an array) once keys stop being sequential
// — e.g. after a delete. Normalize both shapes to a sorted array.
function normalizeEntries(data) {
  if (Array.isArray(data)) return data;
  if (data && typeof data === 'object') {
    return Object.keys(data)
      .map(function (k) { return data[k]; })
      .filter(function (e) { return e && e.id; })
      .sort(function (a, b) { return a.id - b.id; });
  }
  return [];
}

function parseDate(s) {
  var p = s.split('-');
  return new Date(p[0], p[1] - 1, p[2]);
}

function fmtDate(d) {
  // Local date, not UTC: toISOString() would roll evening dates
  // in US timezones forward to the next day.
  var y = d.getFullYear();
  var m = String(d.getMonth() + 1).padStart(2, '0');
  var day = String(d.getDate()).padStart(2, '0');
  return y + '-' + m + '-' + day;
}

function mondayOf(d) {
  var x = new Date(d.getFullYear(), d.getMonth(), d.getDate());
  var day = x.getDay(); // 0 = Sunday
  x.setDate(x.getDate() - ((day + 6) % 7));
  return x;
}

function weekKey(d) {
  return fmtDate(mondayOf(d));
}

// "Months" are 4-week segments starting Monday, Nov 30, 2026 —
// 13 in a year. Weeks before the anchor belong to no month.
var SEGMENT_ANCHOR = parseDate('2026-11-30');
var SEGMENT_DAYS = 28;

function daysBetween(a, b) {
  var ua = Date.UTC(a.getFullYear(), a.getMonth(), a.getDate());
  var ub = Date.UTC(b.getFullYear(), b.getMonth(), b.getDate());
  return Math.round((ub - ua) / 86400000);
}

function segmentIndexForWeek(key) {
  return Math.floor(daysBetween(SEGMENT_ANCHOR, parseDate(key)) / SEGMENT_DAYS);
}

function segmentStartDate(index) {
  var d = new Date(SEGMENT_ANCHOR);
  d.setDate(d.getDate() + index * SEGMENT_DAYS);
  return d;
}

function shortDate(d) {
  return d.toLocaleDateString(undefined, { month: 'short', day: 'numeric' });
}

function segmentLabel(index) {
  var start = segmentStartDate(index);
  var end = new Date(start);
  end.setDate(end.getDate() + SEGMENT_DAYS - 1);
  var range;
  if (start.getFullYear() === end.getFullYear()) {
    range = shortDate(start) + ' – ' + shortDate(end) + ', ' + end.getFullYear();
  } else {
    range =
      shortDate(start) + ', ' + start.getFullYear() +
      ' – ' + shortDate(end) + ', ' + end.getFullYear();
  }
  return 'Month ' + (index + 1) + ' · ' + range;
}

// Weekly points: 8 points once you hit 120 minutes in the week,
// +1 point for every extra 15 minutes. Under 120 = 0.
function calcPoints(minutes) {
  return minutes >= 120 ? 8 + Math.floor((minutes - 120) / 15) : 0;
}

export default {
  name: 'LeaderboardMain',
  data: function () {
    return {
      players: [
        { id: 'aimee', name: 'Aimee' },
        { id: 'alyssa', name: 'Alyssa' }
      ],
      entries: [],
      form: {
        who: 'aimee',
        date: fmtDate(new Date()),
        minutes: null,
        note: ''
      }
    };
  },
  computed: {
    currentWeekKey: function () {
      return weekKey(new Date());
    },
    // The segment in play right now; before Nov 30, 2026 this is
    // Month 1, shown as upcoming.
    currentSegmentIndex: function () {
      return Math.max(0, segmentIndexForWeek(this.currentWeekKey));
    },
    segmentStarted: function () {
      return segmentIndexForWeek(this.currentWeekKey) >= 0;
    },
    weekMinutes: function () {
      return this.minutesForWeek(this.currentWeekKey);
    },
    weekEntries: function () {
      var key = this.currentWeekKey;
      return this.entries
        .filter(function (e) { return weekKey(parseDate(e.date)) === key; })
        .sort(function (a, b) {
          return b.date.localeCompare(a.date) || b.id - a.id;
        });
    },
    allWeekKeys: function () {
      var keys = {};
      this.entries.forEach(function (e) {
        keys[weekKey(parseDate(e.date))] = true;
      });
      keys[this.currentWeekKey] = true;
      return Object.keys(keys).sort();
    },
    monthlyRows: function () {
      var totals = this.segmentTotals(this.currentSegmentIndex);
      return this.players
        .map(function (p) {
          return {
            id: p.id,
            name: p.name,
            points: totals[p.id].points,
            weeksWon: totals[p.id].weeksWon,
            workouts: totals[p.id].workouts,
            minutes: totals[p.id].minutes
          };
        })
        .sort(function (a, b) { return b.points - a.points; });
    },
    pastSegments: function () {
      var self = this;
      var list = [];
      for (var i = this.currentSegmentIndex - 1; i >= 0; i--) {
        var t = self.segmentTotals(i);
        list.push({
          key: i,
          label: segmentLabel(i),
          aimeePts: t.aimee.points,
          alyssaPts: t.alyssa.points
        });
      }
      return list;
    }
  },
  created: function () {
    if (FIREBASE_CONFIGURED) {
      // Shared store: every change from either browser flows in live.
      var self = this;
      onValue(dbRef, function (snap) {
        self.entries = normalizeEntries(snap.val());
      });
    } else {
      this.load();
    }
  },
  methods: {
    load: function () {
      try {
        var raw = localStorage.getItem(STORAGE_KEY);
        var data = raw ? JSON.parse(raw) : [];
        this.entries = Array.isArray(data) ? data : [];
      } catch (e) {
        this.entries = [];
      }
    },
    save: function () {
      if (FIREBASE_CONFIGURED) {
        set(dbRef, this.entries);
      } else {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(this.entries));
      }
    },
    pointsFor: function (minutes) {
      return calcPoints(minutes);
    },
    segmentLabel: function (index) {
      return segmentLabel(index);
    },
    minutesForWeek: function (key) {
      var minutes = { aimee: 0, alyssa: 0 };
      this.entries.forEach(function (e) {
        if (weekKey(parseDate(e.date)) === key) {
          minutes[e.player] += e.minutes;
        }
      });
      return minutes;
    },
    countsForWeek: function (key) {
      var counts = { aimee: 0, alyssa: 0 };
      this.entries.forEach(function (e) {
        if (weekKey(parseDate(e.date)) === key) {
          counts[e.player] += 1;
        }
      });
      return counts;
    },
    // Totals for one 4-week segment: sums the weeks in it.
    segmentTotals: function (segment) {
      var totals = {
        aimee: { points: 0, weeksWon: 0, workouts: 0, minutes: 0 },
        alyssa: { points: 0, weeksWon: 0, workouts: 0, minutes: 0 }
      };
      var self = this;
      this.allWeekKeys.forEach(function (key) {
        if (key > self.currentWeekKey) return;
        if (segmentIndexForWeek(key) !== segment) return;
        var wm = self.minutesForWeek(key);
        var wc = self.countsForWeek(key);
        var pa = calcPoints(wm.aimee);
        var pb = calcPoints(wm.alyssa);
        totals.aimee.points += pa;
        totals.alyssa.points += pb;
        if (pa > pb) totals.aimee.weeksWon += 1;
        else if (pb > pa) totals.alyssa.weeksWon += 1;
        totals.aimee.workouts += wc.aimee;
        totals.alyssa.workouts += wc.alyssa;
        totals.aimee.minutes += wm.aimee;
        totals.alyssa.minutes += wm.alyssa;
      });
      return totals;
    },
    weekLabel: function (key) {
      var start = parseDate(key);
      var end = new Date(start);
      end.setDate(end.getDate() + 6);
      var opts = { month: 'short', day: 'numeric' };
      return (
        'Week of ' +
        start.toLocaleDateString(undefined, opts) +
        ' – ' +
        end.toLocaleDateString(undefined, opts) +
        ', ' +
        end.getFullYear()
      );
    },
    prettyDate: function (dateStr) {
      return parseDate(dateStr).toLocaleDateString(undefined, {
        weekday: 'short',
        month: 'short',
        day: 'numeric'
      });
    },
    playerName: function (id) {
      return id === 'aimee' ? 'Aimee' : 'Alyssa';
    },
    logWorkout: function () {
      var minutes = parseInt(this.form.minutes, 10);
      if (!this.form.date || !minutes || minutes < 1) return;
      this.entries.push({
        id: Date.now(),
        player: this.form.who,
        date: this.form.date,
        minutes: minutes,
        note: (this.form.note || '').trim()
      });
      this.save();
      this.form.minutes = null;
      this.form.note = '';
    },
    deleteEntry: function (id) {
      this.entries = this.entries.filter(function (e) {
        return e.id !== id;
      });
      this.save();
    }
  }
};
</script>

<style scoped>
.leaderboard-page {
  color: var(--text-color, #091610);
}
h1 {
  font-size: 1.5rem;
  margin-bottom: 4px;
}
h2 {
  font-size: 1.15rem;
  margin: 28px 0 10px;
}
.sub {
  opacity: 0.7;
  margin-bottom: 20px;
}
.player-name {
  font-weight: 700;
  font-size: 1.05rem;
}
.player-big {
  font-size: 2rem;
  font-weight: 800;
  line-height: 1.1;
  color: var(--main-blue, #578fad);
}
.player-pts {
  font-size: 0.9rem;
  opacity: 0.7;
}
.rules {
  font-size: 0.9rem;
  opacity: 0.7;
}
.empty {
  opacity: 0.6;
  font-style: italic;
}
.tag {
  font-size: 0.75rem;
  font-weight: 700;
  opacity: 0.6;
  border: 1px solid currentColor;
  border-radius: 6px;
  padding: 1px 6px;
  margin-left: 6px;
}
.weekline {
  padding: 6px 0;
}
.winner {
  color: var(--highlight, #9aae79);
  font-weight: 700;
}
</style>
