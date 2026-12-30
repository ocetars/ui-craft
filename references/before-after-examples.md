# UI Craft 反例与正例参考（Before / After 与工程实现）

本文档整理了 10 条核心 UI 细则的典型“AI 廉价感”反例、成熟产品改进方案，以及前端（HTML / CSS / Tailwind / React）落地要点。

---

## #1 别给每行加彩色左边框

- **场景**：烘焙店「今日订单」列表
- **Before（AI 味）**：5 条订单逐行加上蓝、黄、绿、橙、紫 5 种颜色的 `4px` 左边框，像彩虹色带；列表文字被迫右缩，与上方标题「今日订单」失去左缘对齐。
- **After（成熟产品）**：全部去掉彩色左边框；行内容左缘与标题垂直对齐，仅用 `1px` 浅灰横线分隔；每行保留「加粗商品名 + 数量」「浅灰客户名 · 自提/配送时间」「右侧加粗金额」。
- **代码落地**：
  ```tsx
  // ❌ Bad: 逐行套装饰性彩色左边框
  <li className="border-l-4 border-blue-500 pl-3 py-3">...</li>

  // ✅ Good: 左缘对齐 + 1px 极淡分割线 + 等宽数字右对齐
  <ul className="divide-y divide-neutral-100">
    <li className="flex items-center justify-between py-3.5">
      <div>
        <div className="font-medium text-neutral-900">提拉米苏礼盒 ×2</div>
        <div className="mt-0.5 text-sm text-neutral-500">林晓晴 · 10:30 自提</div>
      </div>
      <span className="font-medium tabular-nums text-neutral-900">¥168</span>
    </li>
  </ul>
  ```

---

## #2 删掉多余的解释文案

- **场景**：「导出交易记录」弹窗
- **Before（AI 味）**：
  - 标题下多了整段导语：“您可以选择需要导出的企业账户与时间范围，系统将自动整理并生成对应格式的数据文件发送至您的下载列表。”
  - `账户` 下拉框下多了说明：“仅包含当前账户已入账的真实交易流水，不含待审核及已撤销记录。”
  - `导出格式`（`CSV` / `PDF`）下多了科普：“CSV 适合导入 Excel 或财务软件二次核算，PDF 适合直接归档打印。”
- **After（成熟产品）**：3 段说明全部删除，只剩干净的 `导出交易记录` → `账户` → `日期范围` → `导出格式 (CSV | PDF)` → 主按钮 `导出记录`。弹窗高度减少近三分之一，信息一眼扫完。
- **自检标准**：把每一句 `<p className="text-muted-foreground">` 遮住，如果用户依然完全知道怎么操作且不会踩坑，就删掉它。

---

## #3 千万别弹窗套弹窗

- **场景**：日历页 → 新建日程
- **Before（AI 味）**：`新建日程` 弹窗里点添加参与人 → 叠出 `添加参与人` 弹窗 → 里面点新建分组 → 再叠出 `新建分组` 弹窗（三层套娃、多重阴影、返回路径混乱）。
- **After（成熟产品）**：收拢为**单层** `新建日程` 弹窗，字段只有 `主题`、`时间`、`参与人`；其中 `参与人` 直接采用**内联标签自动补全输入框**（`林敏 ×` `陈杰 ×` `输入姓名添加…`），无需跳出弹窗。
- **架构替代方案**：
  - 选择/新增关联项 → 内联 Combobox / Tag Input（支持下拉内直接回车新建）
  - 复杂多步骤配置 → 同一 Modal/Drawer 内做 step 切换（顶部 `← 返回`），或直接用独立页面
  - 弹窗内高危确认 → Popover 气泡确认或原位按钮二次确认（`删除` → `确认删除？`）

---

## #4 用大白话，别写鸡汤

- **场景**：「极简云盘」文件管理页
- **Before（AI 味） → After（成熟产品）**：

| 界面位置 | ❌ 鸡汤/隐喻文案 | ✅ 大白话直述 |
| :--- | :--- | :--- |
| 页面标题 | 让文件自由呼吸 | 全部文件 |
| 主操作按钮 | 开启旅程 | 上传文件 |
| 容量模块 | 为灵感腾出更多空间 | 存储空间 |
| 备份模块 | 今晚安心入睡 | 自动备份 |
| 共享模块 | 告别杂乱，轻装前行 | 共享文件夹 |
| 清理模块 | 优雅断舍离 | 回收站 |

- **写文案口诀**：用户看功能页不是为了读散文，而是为了 **0.5 秒定位入口**。名词直呼其名，按钮写清动作结果。

---

## #5 审视一遍，再砍一半

- **场景**：民宿「预约管理」页
- **Before（AI 味）**：
  1. 顶部问候条：`早上好！今天共有 4 位客人即将入住，祝您工作愉快 ✨`
  2. 三个装饰性 KPI 卡片：`128 本月预约` | `94% 入住率` | `4.8 综合评分`
  3. 筛选标签栏：`全部` | `待到来` | `已完成` | `已取消`
  4. 每条预约自带第 3 行冗长记录：`3 天前通过小程序预订 · 已付定金`、`昨日通过电话预订 · 备注延迟退房`
- **After（成熟产品）**：
  - 砍掉问候条、KPI 卡片、筛选栏和每行第 3 行次要日志。
  - 只留顶栏 `预约管理` + `新建预约`，以及清爽的两行式列表：`林晓晴 / 湖景木屋`（左） + `1月8日 – 1月12日`（右）。
- **减法准则**：每多放一个区块，问自己两句话——“用户在这个页面不看它能完成任务吗？”“这条信息放在点击后的详情里是不是更好？”如果答案是“是”，立刻砍掉。

---

## #6 标签只留给异常状态

- **场景**：「顺丰货运 · 运单列表」
- **Before（AI 味）**：每行都有彩色圆角胶囊——3 行蓝色 `运输中`、2 行绿色 `已签收`、1 行红色 `已延误`。满屏红蓝绿，异常运单混在中间极难察觉。
- **After（成熟产品）**：`运输中`、`已签收` 去掉背景色和边框，只用浅灰纯文本呈现；只有 `苏州 → 武汉` 的 `已延误` 保留浅红底红字标签，视线 0.2 秒即可锁定问题单。
- **代码落地**：
  ```tsx
  function StatusCell({ status }: { status: "in_transit" | "delivered" | "delayed" }) {
    if (status === "delayed") {
      return (
        <span className="inline-flex items-center rounded-md bg-red-50 px-2 py-0.5 text-xs font-medium text-red-600">
          已延误
        </span>
      );
    }
    const label = status === "delivered" ? "已签收" : "运输中";
    return <span className="text-sm text-neutral-400">{label}</span>;
  }
  ```

---

## #7 别让页面加载时乱跳

- **场景**：民宿详情预订卡片（房型头图 + 房名 + 价格 + 入离日期 + `立即预订`）
- **Before（AI 味）**：页面先渲染房名、日期和 `立即预订` 在卡片顶部；0.5 秒后房型大图加载完成突然插进顶部，把整个预订区和按钮猛地往下推 200px，用户正要点击直接点偏。
- **After（成熟产品）**：首屏渲染时大图位置已由固定宽高比的灰色占位框锁死，文字和 `立即预订` 按钮一开始就在最终坐标上；图片加载完成后仅平滑淡入，全程零位移（CLS = 0）。
- **代码落地**：
  ```tsx
  <div className="relative aspect-[16/9] w-full overflow-hidden rounded-lg bg-neutral-100">
    <img
      src={room.coverUrl}
      alt={room.name}
      onLoad={() => setLoaded(true)}
      className={`h-full w-full object-cover transition-opacity duration-300 ${
        loaded ? "opacity-100" : "opacity-0"
      }`}
    />
  </div>
  ```

---

## #8 让整行都能直接点击

- **场景**：诊所「患者列表」
- **Before（AI 味）**：5 行患者右侧重复出现 5 个带框小按钮 `[查看]`，视觉重复冗余且点击热区极小。
- **After（成熟产品）**：去掉所有 `[查看]` 按钮，右侧改为极轻的 `>` 箭头；鼠标移到任意位置时整行触发柔和浅灰高亮（`hover:bg-neutral-50`），点击整行直接进入患者详情。
- **代码落地**：
  ```tsx
  <a
    href={`/patients/${patient.id}`}
    className="group flex items-center justify-between rounded-lg px-3 py-3 transition-colors hover:bg-neutral-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-neutral-900"
  >
    <div>
      <div className="font-medium text-neutral-900">{patient.name}</div>
      <div className="text-sm text-neutral-500">下次复诊 {patient.nextVisit}</div>
    </div>
    <ChevronRight className="h-4 w-4 text-neutral-300 transition-colors group-hover:text-neutral-500" />
  </a>
  ```
  - **若行内还需次级操作按钮**：可使用相对定位 + 主链接 `after:absolute after:inset-0`（stretched-link）铺满整行，次级按钮加 `relative z-10` 独立点击，兼顾整行可点与语义化 HTML。

---

## #9 多参考真实成熟产品

- **场景**：「声境商城 · 确认订单」结算页
- **Before（AI 味）**：`合计 ¥1,199.00` 放在顶部标题 `确认订单` 的右侧，中间隔着收货地址、预计送达、支付方式，底部孤零零一个全宽黑色按钮 `立即支付`。
- **成熟产品对标**：
  - **Apple Store**：`总计 ¥1,199` 紧贴在 `立即下单` 上方
  - **主流电商**：`实付 ¥1,199` 紧贴在 `提交订单` 上方
  - **外卖结算**：`合计 ¥68.00` 紧贴在 `去支付` 上方
- **After（成熟产品）**：将 `实付合计` 与加粗 `¥1,199.00` 移到底部分割线下方、直接紧贴全宽 `立即支付` 按钮正上方。用户在点击付钱前的最后一眼，金额就在手指旁边。
- **高频场景速查**：
  - 结算/提交页 → 最终费用/后果紧贴主按钮
  - 列表 + 详情 → 优先参考 Linear / Stripe / Apple Settings（清晰主副层级 + 整行可点）
  - 消息/通知 → 左侧固定圆形头像 + 中间两行文本（姓名+截断预览）+ 右上角短时间戳

---

## #10 骨架屏要和真实结构一致

- **场景**：「云端课堂 · 消息」列表
- **Before（AI 味）**：加载中展示 2×2 四个大灰块；加载完突然变成 5 行纵向消息列表（圆形姓氏头像 + 老师/同学姓名 + 一行消息摘要 + 右侧时间戳），结构完全错位，视觉跳变强烈。
- **After（成熟产品）**：骨架屏精确呈现 5 行纵向列表，每行左侧同尺寸圆形骨架、中间上方短条（姓名）+ 下方长短不一的较长条（消息预览）、右侧极短条（时间），行高与间距与真实列表一致。
- **代码落地**：
  ```tsx
  const PREVIEW_WIDTHS = ["w-3/4", "w-2/3", "w-4/5", "w-1/2", "w-3/5"];

  export function MessageListSkeleton() {
    return (
      <ul className="divide-y divide-neutral-100" aria-busy="true" aria-label="加载消息中">
        {PREVIEW_WIDTHS.map((width, i) => (
          <li key={i} className="flex items-start gap-3 py-3.5 animate-pulse">
            <div className="h-9 w-9 shrink-0 rounded-full bg-neutral-200" />
            <div className="min-w-0 flex-1 space-y-2 pt-0.5">
              <div className="h-3.5 w-16 rounded bg-neutral-200" />
              <div className={`h-3 ${width} rounded bg-neutral-100`} />
            </div>
            <div className="mt-1 h-3 w-8 shrink-0 rounded bg-neutral-100" />
          </li>
        ))}
      </ul>
    );
  }
  ```
