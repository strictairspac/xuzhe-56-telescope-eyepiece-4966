<script setup lang="ts">
import { computed, ref } from 'vue'

// 三条实测路线（中断恢复后只续测未完成的；同一路线重试登记不重复计数，
// 再测一次得到相同读数仍只算这一次实测），向外为正方向。
const measures = [
  { id: 'ab', from: '甲', to: '乙', steps: 2 },
  { id: 'bc', from: '乙', to: '丙', steps: 2 },
  { id: 'ac', from: '甲', to: '丙', steps: 7 },
] as const

type MeasureId = (typeof measures)[number]['id']

interface CardOption {
  b: number
  c: number
  exact: number
  worst: number
  note: string
}

// 全部整格刻法中的帕累托前沿（甲恒刻 0）：先比直接合焦次数，再比最差一次拧几格。
const tiers: { name: string; cards: CardOption[] }[] = [
  {
    name: '第一优先：直接合焦最多（2 次）',
    cards: [
      { b: 2, c: 4, exact: 2, worst: 3, note: '推荐：甲乙、乙丙两条常换的相邻路线都直接合焦' },
      { b: 2, c: 7, exact: 2, worst: 3, note: '甲乙、甲丙合焦，乙丙不达标' },
      { b: 5, c: 7, exact: 2, worst: 3, note: '乙丙、甲丙合焦，甲乙不达标' },
    ],
  },
  {
    name: '折中：1 次直接合焦，最差 2 格',
    cards: [
      { b: 2, c: 5, exact: 1, worst: 2, note: '甲乙合焦' },
      { b: 2, c: 6, exact: 1, worst: 2, note: '甲乙合焦' },
      { b: 3, c: 5, exact: 1, worst: 2, note: '乙丙合焦' },
      { b: 3, c: 7, exact: 1, worst: 2, note: '甲丙合焦' },
      { b: 4, c: 6, exact: 1, worst: 2, note: '乙丙合焦' },
      { b: 4, c: 7, exact: 1, worst: 2, note: '甲丙合焦' },
    ],
  },
  {
    name: '第二优先极值：没有直接合焦，但每条最多补 1 格',
    cards: [{ b: 3, c: 6, exact: 0, worst: 1, note: '最差一次只拧 1 格，为全部刻法中最少' }],
  },
]

const allCards = tiers.flatMap(tier => tier.cards)
const selectedIndex = ref(0)
const card = computed(() => allCards[selectedIndex.value])
const positions = computed(() => ({ 甲: 0, 乙: card.value.b, 丙: card.value.c }))

function residual(id: MeasureId): number {
  const m = measures.find(item => item.id === id)!
  if (id === 'ab') return m.steps - (card.value.b - 0)
  if (id === 'bc') return m.steps - (card.value.c - card.value.b)
  return m.steps - (card.value.c - 0)
}

// e > 0：刻位差不够，换镜后还要向外补 e 格；e < 0：刻过了，向内回 |e| 格。
function correction(e: number): string {
  if (e === 0) return '直接合焦，不补'
  return e > 0 ? `向外补 ${e} 格` : `向内回 ${Math.abs(e)} 格`
}

const forwardRows = computed(() =>
  measures.map(m => ({ ...m, gap: m.steps - residual(m.id), e: residual(m.id) })),
)

// 倒换沿原路退回：格数相同，方向相反。
const returnRows = computed(() =>
  measures.map(m => ({ ...m, e: -residual(m.id) })).reverse(),
)

const rulerTicks = Array.from({ length: 8 }, (_, i) => i)
</script>

<template>
  <section class="panel scale-card" data-testid="scale-card">
    <h2>换镜刻度卡</h2>
    <p>甲镜定零，刻度向调焦筒外侧递增；每枚目镜只刻一个整格，倒换时沿原路退回。</p>

    <dl class="measure-grid">
      <div v-for="m in measures" :key="m.id">
        <dt>{{ m.from }} → {{ m.to }}</dt>
        <dd>实测向外 {{ m.steps }} 格</dd>
      </div>
    </dl>
    <p class="key-note">
      关键关系：两条相邻路线相加为 2＋2＝4 格，而甲直换丙实测 7 格，相差 3 格。
      因此三条路线不可能同时直接合焦——任意两条做准，第三条必差 3 格；所有候选卡的补格绝对值之和恒为 3。
    </p>

    <div class="tier-list">
      <div v-for="tier in tiers" :key="tier.name" class="tier">
        <h3>{{ tier.name }}</h3>
        <div class="option-row">
          <button
            v-for="option in tier.cards"
            :key="`${option.b}-${option.c}`"
            type="button"
            class="option"
            :class="{ active: option === card }"
            :aria-pressed="option === card"
            @click="selectedIndex = allCards.indexOf(option)"
          >
            <span class="option-marks">甲 0 · 乙 {{ option.b }} · 丙 {{ option.c }}</span>
            <span class="option-stats">合焦 {{ option.exact }} 次 ／ 最差 {{ option.worst }} 格</span>
            <span class="option-note">{{ option.note }}</span>
          </button>
        </div>
      </div>
    </div>

    <div class="ruler" role="img" aria-label="当前刻位示意：甲在 0、乙在乙刻位、丙在丙刻位">
      <div class="ruler-track">
        <span v-for="tick in rulerTicks" :key="tick" class="tick" :style="{ left: `${(tick / 7) * 100}%` }">
          <i></i><small>{{ tick }}</small>
        </span>
        <span
          v-for="name in ['甲', '乙', '丙']"
          :key="name"
          class="lens-mark"
          :style="{ left: `${(positions[name] / 7) * 100}%` }"
        >
          <b>{{ name }}</b><small>{{ positions[name] }}</small>
        </span>
      </div>
      <p class="ruler-arrow">← 向内回 ｜ 零位（甲） ｜ 向外调 →</p>
    </div>

    <div class="table-scroll">
      <table>
        <thead>
          <tr><th>换镜路线</th><th>实测需要</th><th>刻度差</th><th>残差</th><th>补法</th></tr>
        </thead>
        <tbody>
          <tr v-for="row in forwardRows" :key="row.id">
            <td>{{ row.from }} → {{ row.to }}</td>
            <td>向外 {{ row.steps }} 格</td>
            <td>{{ row.gap }} 格</td>
            <td>{{ row.e > 0 ? `+${row.e}` : row.e }}</td>
            <td :class="{ zero: row.e === 0 }">{{ correction(row.e) }}</td>
          </tr>
          <tr v-for="row in returnRows" :key="`r-${row.id}`" class="return-row">
            <td>{{ row.to }} → {{ row.from }}（原路退回）</td>
            <td>向内 {{ row.steps }} 格</td>
            <td>—</td>
            <td>{{ row.e > 0 ? `+${row.e}` : row.e }}</td>
            <td :class="{ zero: row.e === 0 }">{{ correction(row.e) }}</td>
          </tr>
        </tbody>
      </table>
    </div>

    <ul class="count-rules">
      <li>三条路线今晚各换一次；中断后恢复只续测未完成的路线，已测路线不重测。</li>
      <li>重试登记的是同一次实测，不重复计入；另测一次得到相同读数，仍只算这一条路线的一次实测。</li>
      <li>倒换与正向残差同格数、反方向：正向向外补几格，退回就向内回几格，反之亦然。</li>
    </ul>
  </section>
</template>

<style scoped>
.scale-card { display: grid; gap: 16px; }
.measure-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 12px; margin: 0; }
.measure-grid div { background: var(--panel-strong); padding: 12px 14px; border-left: 3px solid var(--accent); }
.measure-grid dt { font-weight: 600; font-size: 14px; }
.measure-grid dd { margin: 3px 0 0; color: var(--muted); font-size: 13px; }
.key-note { background: var(--accent-soft); padding: 11px 14px; font-size: 13.5px; margin: 0; }
.tier-list { display: grid; gap: 14px; }
.tier h3 { color: var(--muted); font-size: 13px; letter-spacing: .04em; }
.option-row { display: flex; flex-wrap: wrap; gap: 10px; }
.option {
  text-align: left; min-width: 168px; flex: 1 1 200px; display: grid; gap: 2px;
  padding: 10px 12px; background: var(--bg); border: 1px solid var(--line); color: var(--fg);
}
.option.active { border: 2px solid var(--accent); padding: 9px 11px; background: var(--panel-strong); }
.option-marks { font-family: var(--code); font-weight: 600; font-size: 14px; }
.option-stats { font-size: 12.5px; color: var(--fg); }
.option-note { font-size: 12px; color: var(--muted); }
.ruler { padding: 22px 14px 8px; background: var(--panel-strong); }
.ruler-track { position: relative; height: 64px; margin: 0 6px; }
.tick { position: absolute; top: 0; transform: translateX(-50%); display: grid; justify-items: center; gap: 3px; }
.tick i { display: block; width: 1px; height: 12px; background: var(--muted); }
.tick small { font-family: var(--code); font-size: 11px; color: var(--muted); }
.lens-mark {
  position: absolute; top: 22px; transform: translateX(-50%); display: grid; justify-items: center; gap: 2px;
}
.lens-mark b {
  display: grid; place-items: center; width: 30px; height: 30px; border-radius: 50%;
  background: var(--accent); color: var(--inverse); font-size: 14px;
}
.lens-mark small { font-family: var(--code); font-size: 11px; color: var(--muted); }
.ruler-arrow { text-align: center; font-size: 12px; color: var(--muted); margin: 6px 0 0; }
.return-row td { color: var(--muted); }
td.zero { color: var(--good); font-weight: 600; }
.count-rules { margin: 0; padding-left: 20px; display: grid; gap: 6px; color: var(--muted); font-size: 13px; }
@media (max-width: 720px) {
  .measure-grid { grid-template-columns: 1fr; }
}
</style>
