<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import japaneseData from './files/japanese.json'

// 内部哨兵值，避免和 json 里的 unit1/chapter1 等 key 冲突
const ALL = '__all__'
const allUnits = Object.keys(japaneseData)
const unitOptions = [ALL, ...allUnits]
const selectedUnit = ref(allUnits[0])

// 单元选「全部」时章节强制空白且禁用；否则章节为「全部」+ 该单元下的章节
const chapters = computed(() =>
  selectedUnit.value === ALL ? [''] : [ALL, ...Object.keys(japaneseData[selectedUnit.value] || {})]
)
const selectedChapter = ref(ALL)

// 单词个数（用平方数，方便排成近似围棋棋盘的方格）
const countOptions = [9, 16, 25, 36, 49, 64, 81, 100]
const selectedCount = ref(16)

// 显示字段：全显示 / 假名 / 日语汉字 / 中文
const fieldIndex = { kana: 0, japanese: 1, chinese: 2 }
const displayMode = ref('all')
const modeButtons = [
  { key: 'all', label: '全显示' },
  { key: 'kana', label: '假名' },
  { key: 'japanese', label: '日语' },
  { key: 'chinese', label: '中文' }
]

// 抽词范围：
// - 单元=全部 → 章节空白，从所有单词中随机抽
// - 章节=全部 → 从当前单元的所有章节中抽
// - 否则 → 从当前单元的具体章节中抽
const words = computed(() => {
  if (selectedUnit.value === ALL) {
    return allUnits.flatMap(u => Object.values(japaneseData[u] || {}).flat())
  }
  const unitData = japaneseData[selectedUnit.value] || {}
  if (selectedChapter.value === ALL) {
    return Object.values(unitData).flat()
  }
  return unitData[selectedChapter.value] || []
})
const scopeLabel = computed(() => {
  if (selectedUnit.value === ALL) return '全部单元'
  if (selectedChapter.value === ALL) return `第${selectedUnit.value}单元 全部章节`.replace('unit', '')
  return `第${selectedUnit.value}单元 第${selectedChapter.value}课 `.replace('unit', '').replace('chapter', '')
})
const cells = ref([])
const cols = computed(() => Math.ceil(Math.sqrt(cells.value.length)) || 1)

// 洗牌：随机打乱后取前 N 个，保证同一棋盘内单词不重复
function shuffle(list) {
  const arr = [...list]
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[arr[i], arr[j]] = [arr[j], arr[i]]
  }
  return arr
}

function generateBoard() {
  const pool = words.value
  const size = Math.min(selectedCount.value, pool.length)
  cells.value = shuffle(pool).slice(0, size).map((word, i) => ({
    id: `${Date.now()}-${i}`,
    word,
    revealed: false
  }))
}

// 格子上显示的内容；日语汉字为空时回退到假名
function cellText(cell) {
  return cell.word[fieldIndex[displayMode.value]] || cell.word[0] || ''
}

// 全显示模式下，一个格子同时展示假名 / 日语汉字 / 中文三行
function cellLines(cell) {
  if (displayMode.value === 'all') {
    return [
      { text: cell.word[0] || '', cls: 'line-kana' },
      { text: cell.word[1] || cell.word[0] || '', cls: 'line-jp' },
      { text: cell.word[2] || '', cls: 'line-cn' }
    ]
  }
  return [{ text: cellText(cell), cls: '' }]
}

// 点击格子翻开答案：当前已是中文则显示假名，否则显示中文释义；全显示时无需翻开
function answerText(cell) {
  if (displayMode.value === 'all') return ''
  return displayMode.value === 'chinese'
    ? (cell.word[0] || '')
    : (cell.word[2] || cell.word[0] || '')
}

function answerText2(cell) {
  if (displayMode.value === 'all') return ''
  if (displayMode.value === 'chinese') return ''
  return cell.word[0]
}

function textClass(text) {
  const len = (text || '').length
  if (len > 12) return 'len-long'
  if (len > 8) return 'len-mid'
  return ''
}

watch(selectedUnit, () => {
  // 单元=全部时章节置空（禁用），否则回到章节「全部」
  selectedChapter.value = selectedUnit.value === ALL ? '' : ALL
  generateBoard()
})
watch([selectedChapter, selectedCount], generateBoard)

onMounted(generateBoard)
</script>

<ClientOnly>
  <div class="jp-container">
    <!-- 控制栏 -->
    <div class="control-bar">
      <div class="control-item">
        <label>单词个数</label>
        <el-select v-model="selectedCount" style="width: 120px">
          <el-option v-for="n in countOptions" :key="n" :label="`${n} 个`" :value="n" />
        </el-select>
      </div>
      <div class="control-item">
        <label>单元</label>
        <el-select v-model="selectedUnit" style="width: 120px">
          <el-option v-for="u in unitOptions" :key="u" :label="u === ALL ? '全部' : u" :value="u" />
        </el-select>
      </div>
      <div class="control-item">
        <label>章节</label>
        <el-select v-model="selectedChapter" style="width: 120px" :disabled="selectedUnit === ALL">
          <el-option v-for="c in chapters" :key="c" :label="c === ALL ? '全部' : c" :value="c" />
        </el-select>
      </div>
      <div class="control-item">
        <label>显示内容</label>
        <div class="mode-buttons">
          <el-button
            v-for="btn in modeButtons"
            :key="btn.key"
            :type="displayMode === btn.key ? 'primary' : 'info'"
            @click="displayMode = btn.key"
          >{{ btn.label }}</el-button>
        </div>
      </div>
      <div class="control-item">
        <label>&nbsp;</label>
        <el-button type="success" plain @click="generateBoard">换一批</el-button>
      </div>
    </div>
    <div class="status-line">
      {{ scopeLabel }} 共 {{ words.length }} 个单词，当前随机显示 {{ cells.length }} 个（不重复）·
      {{ displayMode === 'all' ? '全显示模式：假名 / 日语 / 中文' : '点击格子翻开答案1' }}
    </div>
    <!-- 显示栏：棋盘式格子 -->
    <div class="board" :style="{ gridTemplateColumns: `repeat(${cols}, minmax(0, 1fr))` }">
        <!-- :title="cell.word.filter(Boolean).join(' / ')" -->
      <div
        v-for="cell in cells"
        :key="cell.id"
        class="cell"
        :class="{ revealed: cell.revealed }"
        @click="cell.revealed = !cell.revealed"
      >
        <div class="cell-lines">
          <span
            v-for="(line, li) in cellLines(cell)"
            :key="li"
            class="cell-text"
            :class="displayMode === 'all' ? line.cls : textClass(line.text)"
          >{{ line.text }}</span>
        </div>
        <span v-if="cell.revealed && answerText2(cell) && displayMode == 'japanese'" class="cell-answer2" :class="textClass(answerText2(cell))">{{ answerText2(cell) }}</span>
        <span v-if="cell.revealed && answerText(cell)" class="cell-answer" :class="textClass(answerText(cell))">{{ answerText(cell) }}</span>
      </div>
    </div>
  </div>
</ClientOnly>

<style scoped>
.jp-container {
  max-width: 1080px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.control-bar {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 16px;
  padding: 18px 20px;
  background: #f5f7fa;
  border: 1px solid #e4e7ed;
  border-radius: 12px;
}

.control-item {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.control-item label {
  font-size: 13px;
  font-weight: 600;
  color: #606266;
}

.mode-buttons {
  display: flex;
  gap: 8px;
}

.status-line {
  font-size: 13px;
  color: #909399;
  padding: 0 4px;
}

.board {
  display: grid;
  gap: 3px;
  padding: 14px;
  background: #d9c9a3;
  border: 1px solid #c9b78e;
  border-radius: 12px;
  box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.25);
}

.cell {
  position: relative;
  aspect-ratio: 1 / 1;
  background: #fdfbf4;
  border-radius: 5px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 6px;
  cursor: pointer;
  overflow: hidden;
  transition: transform 0.15s, box-shadow 0.15s, background 0.15s;
}

.cell:hover {
  transform: translateY(-2px);
  background: #fff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1;
}

.cell.revealed {
  background: #fff8e6;
  box-shadow: inset 0 0 0 2px #e6a23c;
}

.cell-text {
  font-size: 19px;
  font-weight: 600;
  line-height: 1.25;
  color: #303133;
  text-align: center;
  word-break: break-all;
}

.cell-text.len-mid { font-size: 15px; }
.cell-text.len-long { font-size: 12px; }

.cell-lines {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  width: 100%;
}

.cell-text.line-kana { font-size: 14px; color: #606266; font-weight: 500; }
.cell-text.line-jp   { font-size: 17px; color: #303133; font-weight: 700; }
.cell-text.line-cn   { font-size: 12px; color: #909399; font-weight: 400; }

.cell-answer {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 3px 4px;
  background: rgba(230, 162, 60, 0.92);
  color: #fff;
  font-size: 12px;
  line-height: 1.2;
  text-align: center;
  word-break: break-all;
}

.cell-answer2 {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 20px;
  padding: 3px 4px;
  background: rgba(230, 162, 60, 0.92);
  color: #fff;
  font-size: 12px;
  line-height: 1.2;
  text-align: center;
  word-break: break-all;
}

.cell-answer.len-mid { font-size: 11px; }
.cell-answer.len-long { font-size: 10px; }

@media (max-width: 960px) {
  .cell-text { font-size: 15px; }
  .cell-text.len-mid { font-size: 12px; }
  .cell-text.len-long { font-size: 10px; }
}
</style>
