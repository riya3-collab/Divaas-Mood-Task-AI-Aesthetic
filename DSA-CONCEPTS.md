# 📚 DSA Concepts — Mood-Task AI Aesthetic Edition

> Documenting the Data Structures & Algorithms powering this app.
> Built for KK Wagh College of Engineering, Nashik — DSAI Branch
> Author: Trupti (Divaa) · 2026

---

## 1. Array of Objects — Task Storage

**Concept:** All tasks are stored as an array of JavaScript objects. Each object is a task record with typed fields.

**Big-O:**
| Operation | Complexity |
|-----------|-----------|
| Access by index | O(1) |
| Search by id | O(n) |
| Insert at front (`unshift`) | O(n) |
| Insert at back (`push`) | O(1) |
| Iterate all tasks | O(n) |

**Implementation:**

```javascript
// Data structure
const tasks = [
  { id: 1, title: 'Arrays & Strings Mastery', energy: 'high', category: 'dsa', done: false, date: '2026-01-01T10:00:00Z' },
  { id: 2, title: 'Build Portfolio V4',        energy: 'medium', category: 'design', done: false, date: '2026-01-01T11:00:00Z' },
];

// O(1) — Add a new task at the front
tasks.unshift({ id: Date.now(), title: 'New Task', energy: 'high', category: 'dsa', done: false, date: new Date().toISOString() });

// O(n) — Find a task by id
const task = tasks.find(t => t.id === targetId);

// O(n) — Render all tasks to DOM
tasks.forEach((task, index) => renderTaskCard(task, index));
```

**In the app:** Every task is an object in the `tasks` array. When you click "Add to Flow", the new task is unshifted to the front (O(n) shift, but small n). The array is serialized to JSON and stored in `localStorage`.

---

## 2. Custom Comparator Sort — Mood-Based Ordering

**Concept:** JavaScript's built-in `.sort()` uses Timsort internally. We pass a custom comparator function that orders tasks based on how well their energy level matches the current mood, then by energy descending.

**Big-O:**
| Operation | Complexity |
|-----------|-----------|
| Sort (Timsort, best) | O(n log n) |
| Sort (worst case) | O(n log n) |
| Comparator call | O(1) |

**Implementation:**

```javascript
const MOOD_WEIGHT = { low: 1, medium: 2, high: 3 };

// O(n log n) — sort by mood match, then by energy level
function softSortByMood(currentMood) {
  tasks.sort((a, b) => {
    // Tasks matching currentMood float to top
    const aMatch = MOOD_WEIGHT[a.energy] === MOOD_WEIGHT[currentMood] ? 1 : 0;
    const bMatch = MOOD_WEIGHT[b.energy] === MOOD_WEIGHT[currentMood] ? 1 : 0;
    if (bMatch !== aMatch) return bMatch - aMatch;    // mood-match priority
    return MOOD_WEIGHT[b.energy] - MOOD_WEIGHT[a.energy]; // then energy descending
  });
}

// Example: currentMood = 'medium'
// Before: [high, low, medium, high, low]
// After:  [medium, high, high, low, low]
```

**In the app:** Every time you tap a mood button (🌙 ☁️ ✨), `softSortByMood()` is called instantly, reordering your task list so the most relevant tasks appear first.

---

## 3. Bubble Sort — Animated Visualizer

**Concept:** Bubble Sort repeatedly steps through the array, compares adjacent elements, and swaps them if they are in the wrong order. The largest elements "bubble up" to the end with each pass. This is implemented with `async/await` to animate each comparison step.

**Big-O:**
| Case | Complexity |
|------|-----------|
| Best (already sorted) | O(n) |
| Average | O(n²) |
| Worst (reverse sorted) | O(n²) |
| Space | O(1) in-place |

**Implementation:**

```javascript
// O(n²) — animated bubble sort with async delays
async function visualSortTasks() {
  const n = tasks.length;

  for (let i = 0; i < n - 1; i++) {          // n-1 passes
    for (let j = 0; j < n - i - 1; j++) {    // shrinking inner loop

      // Highlight the two cards being compared (glow animation)
      renderTasks([j, j + 1], 'sorting');
      await sleep(420);                        // wait so user can see

      // Swap if left task has lower energy than right task
      if (MOOD_WEIGHT[tasks[j].energy] < MOOD_WEIGHT[tasks[j + 1].energy]) {
        [tasks[j], tasks[j + 1]] = [tasks[j + 1], tasks[j]];  // ES6 swap
        renderTasks([j, j + 1], 'sorting');
        await sleep(420);
      }
    }
  }
  // Result: tasks sorted by energy descending (high → medium → low)
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

**Trace example (n=3, energies: [low, high, medium]):**
```
Pass 1, j=0: compare low vs high  → swap  → [high, low, medium]
Pass 1, j=1: compare low vs medium → swap → [high, medium, low]
Pass 2, j=0: compare high vs medium → ok  → [high, medium, low]
Done. ✦
```

**In the app:** Clicking "🎬 Visualize Bubble Sort" triggers this animation. Each pair of task cards that is being compared glows pink simultaneously, and you watch the swap happen in real time.

---

## 4. Filter + Reduce — Task Analytics

**Concept:** JavaScript array higher-order functions `filter()` and `reduce()` are used to derive analytics from the tasks array without mutating it. Both run in O(n).

**Big-O:**
| Operation | Complexity |
|-----------|-----------|
| `filter()` | O(n) |
| `reduce()` | O(n) |
| Chained `filter + reduce` | O(n) |

**Implementation:**

```javascript
// O(n) — count pending tasks by energy level
function getEnergyBreakdown(tasks) {
  const pending = tasks.filter(t => !t.done);  // O(n) — creates new array

  return pending.reduce((acc, task) => {
    acc[task.energy] = (acc[task.energy] || 0) + 1;
    return acc;
  }, { low: 0, medium: 0, high: 0 });           // O(n) — accumulate counts
}

// Example output: { low: 1, medium: 2, high: 3 }

// O(n) — AI suggestion: count high-energy pending tasks
const highCount = tasks
  .filter(t => !t.done)           // pending only
  .filter(t => t.energy === 'high') // high energy only
  .length;                          // count

// O(n) — completion rate as percentage
const completionRate = tasks.reduce((acc, t) => {
  acc.total++;
  if (t.done) acc.done++;
  return acc;
}, { total: 0, done: 0 });
const rate = (completionRate.done / completionRate.total * 100).toFixed(1);
```

**In the app:** `updateAI()` uses filter chains to count high-energy pending tasks and generate the context-aware suggestion message. The stats bar uses reduce to count total completions.

---

## 5. Hash Map — Energy Log (O(1) Lookup)

**Concept:** The energy log stores task completion counts indexed by the hour of day (0–23). This is implemented as a plain JavaScript object used as a hash map, providing O(1) read and write per entry. The 24 buckets map directly to the 24 hours of the day.

**Big-O:**
| Operation | Complexity |
|-----------|-----------|
| Insert / increment | O(1) |
| Lookup by hour | O(1) |
| Iterate all 24 hours | O(24) = O(1) constant |
| Serialize to JSON | O(24) = O(1) constant |

**Implementation:**

```javascript
// Hash map: { "hour": count }
let energyLog = {};

// O(1) — log a task completion at the current hour
function logEnergy() {
  const hour = String(new Date().getHours()); // key: "0" to "23"
  energyLog[hour] = (energyLog[hour] || 0) + 1; // increment bucket
  localStorage.setItem('energy_log_aesthetic', JSON.stringify(energyLog));
}

// O(1) per lookup — build chart data for 24 hours
function getChartData() {
  return Array.from({ length: 24 }, (_, h) => energyLog[String(h)] || 0);
  // Each lookup energyLog[h] is O(1)
}

// O(1) — find peak productivity hour
function getPeakHour() {
  const data = getChartData();
  const max  = Math.max(...data);
  return max > 0 ? data.indexOf(max) : null;
}

// Example energyLog after a day of use:
// { "9": 2, "10": 4, "14": 1, "21": 3 }
// Reveals you're most productive at 10:00 AM
```

**In the app:** Every time you mark a task complete, `logEnergy()` fires and increments the current hour's bucket. Chart.js renders this 24-bucket hash map as the energy heatmap. Your peak hour is displayed in real time in the stats bar.

---

## Summary Table

| # | DSA Concept | Used For | Time Complexity | Space |
|---|-------------|----------|-----------------|-------|
| 1 | Array of Objects | Task storage & rendering | O(n) iterate | O(n) |
| 2 | Custom Sort (Timsort) | Mood-based task ordering | O(n log n) | O(log n) |
| 3 | Bubble Sort | Animated visualizer | O(n²) | O(1) |
| 4 | Filter + Reduce | AI analytics & stats | O(n) | O(1) |
| 5 | Hash Map | Energy log by hour | O(1) per op | O(24) |

---

*✦ These five concepts cover approximately 60% of typical DSA interview questions at FAANG companies — and now you've seen them all in a beautiful, working app. ⟡*
