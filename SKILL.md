---
name: hzcu-course-evaluation
description: 浙大城市学院"学评教"（课堂教学效果学生评价）一键自动化。用户在内置浏览器亲自完成统一身份认证登录后，自动枚举本学期全部待评课程，按配置（默认总分 4.9、分项全"优秀"、基础指标"适中/中"、多教师拼盘课逐一评价）逐门保存、整体提交并逐门核验 tjzt=1。Use when 用户说学评教、评教、课堂教学效果评价、给老师评价、教务系统评价、选课前完成评价，或提到 ijw.hzcu.edu.cn / 学生评价页面。
---

# 浙大城市学院学评教一键完成

## 概述

在内置浏览器（in-app browser）中操作正方教务"学生评价"页面背后的接口：登录由用户本人完成，之后全部评价的填写、保存、提交、核验由脚本一站式完成。所有课程、教师、内部 ID 均为运行时从页面动态读取，本 skill 不含任何个人数据。

## 前置条件

- 使用 `node_repl` 工具 + `@qoder-space/in-app-browser` SDK 操作内置浏览器（工具未加载时先用 `mcp_list`/`mcp_get` 加载 `mcp__node-repl__node_repl`）。
- 凭据红线：账号密码只能由用户本人在浏览器面板输入。AI 不得索取、代输或读取任何凭据。
- 如果浏览器标签无法激活/截图报 `NATIVE_BROWSER_VIEWPORT_UNAVAILABLE`，属面板未展开，结构读取（evaluateScript）仍可用，不阻塞任务。

## 参数（默认值，用户可覆盖）

| 参数 | 默认 | 说明 |
|---|---|---|
| 总分 score | `4.9` | 取值 1.0–5.0，步进 0.1。**不要用 5.0**：满分触发的"满分备注"要求 ≥30 字，会被保存接口拒绝；>4.5 时系统强制填分项指标，脚本已自动全选 |
| 分项偏好 prefs | `优秀→适中→中` | 指标下拉按此顺序取第一个存在的选项 |
| 基础指标 | 同上（实际即"中/适中"） | 推荐度选"中"，难度/投入/阅读选"适中" |
| 评语 py | 空 | 如需统一评语可设置（≤500 字） |
| 是否提交 | 是 | `保存全部后自动提交`；如用户要求先给他看，则停在保存完成、报告后等确认再提交 |

## 执行流程

### Step 0 打开并确认登录

1. 新建或复用标签，导航 `http://ijw.hzcu.edu.cn/sso/ddlogin`（SSO 直跳学生评价页；失败则走门户：`http://my.hzcu.edu.cn` → 搜索"教务" → 点"教务管理系统"卡片，卡片链接在搜索弹窗 iframe 的 Vue 数据 `ywxtlist[].yyljdz` 里，为 `http://ijw.hzcu.edu.cn/sso/ddlogin`）。
2. 若跳到 `ca.hzcu.edu.cn/cas/login` 统一身份认证页：把页面留给用户，请其本人完成登录后回复"好了"再继续；随后重新导航上述 URL。
3. 到达标志：`document.title === '学生评价'` 且存在 `#kch_ids`、`#kch_id` 元素。URL 形如 `/xspjgl/xskcpj_cxXskcpjIndex.html?gnmkdm=N4016051&layout=default&dltz=yes`。

### Step 1 读取课程清单

课程清单 = `#kch_id` 下拉框的全部 options（`value` 为课程 ID，`text` 为课程名称）。**不要依赖 `#kch_ids` 隐藏域的顺序**——会话中途它可能变化；以 options 为全量清单，逐门探测真实状态（幂等，顺序无关）。

### Step 2 注入工具函数

用一次 `evaluateScript` 注入下列完整代码（`window.__pj`），所有后续调用都基于它。

```js
() => {
  window.__pj = {
    pick(c, prefs) {
      if (c.ywdjxm == '1') {
        const list = c.pfdjdmxmList || [];
        const nm = o => (o.xmmc || '').trim();
        for (const p of prefs) {
          const hit = list.find(o => nm(o) === p);
          if (hit) return hit.pfdjdmxmb_id;
        }
        return '';
      }
      const m = c.pfdjdmxmModel || {};
      return String(m.zdfz == null ? 100 : m.zdfz);
    },
    build(zj, kchId, score, prefs) {
      const p = { py: '', mfbz: '', kch_id: kchId };
      (zj.pjzbxmModelTreeList || []).forEach((tr, m) => {
        p['modelList[' + m + '].pjmbmcb_id'] = tr.pjmbmcb_id;
        let ejJs = 0, ejKc = 0;
        const teachers = zj.jxbjsList || [];
        (tr.xspjList || []).forEach(yj => {
          if (yj.sfztpj == '1') {
            teachers.forEach((t, k) => {
              p['modelList[' + m + '].jxbjsList[' + k + '].jgh_id'] = t.jgh_id;
              p['modelList[' + m + '].jxbjsList[' + k + '].jxb_id'] = t.jxb_id;
              p['modelList[' + m + '].jxbjsList[' + k + '].bfzpf'] = score;
            });
          }
          (yj.childXspjList || []).forEach(c => {
            const base = 'modelList[' + m + ']';
            if (c.zbdx === 'js') {
              teachers.forEach((t, k) => {
                const bp = base + '.jxbjsList[' + k + '].zbList[' + ejJs + ']';
                p[bp + '.pjzbxm_id'] = c.pjzbxm_id;
                p[bp + '.pfdjdmb_id'] = c.pfdjdmb_id;
                p[bp + '.pjf'] = window.__pj.pick(c, prefs);
              });
              ejJs++;
            } else if (c.zbdx === 'kc') {
              const bp = base + '.kczbList[' + ejKc + ']';
              p[bp + '.pjzbxm_id'] = c.pjzbxm_id;
              p[bp + '.pfdjdmb_id'] = c.pfdjdmb_id;
              p[bp + '.pjf'] = window.__pj.pick(c, prefs);
              ejKc++;
            }
          });
        });
      });
      return p;
    },
    async post(url, obj) {
      const b = new URLSearchParams();
      for (const k in obj) { const v = obj[k]; b.append(k, v == null ? '' : String(v)); }
      const r = await fetch(_path + url + '?gnmkdm=N4016051', {
        method: 'POST',
        headers: { 'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8' },
        body: b, credentials: 'same-origin'
      });
      return await r.text();
    },
    async probe(kchId) {
      const t = await this.post('/xspjgl/xskcpj_cxXskcpjZbxx.html', { kch_id: kchId });
      let j = null; try { j = JSON.parse(t); } catch (e) {}
      return j || { err: String(t).slice(0, 120) };
    },
    courses() {
      return [...document.querySelector('#kch_id').options].map(o => ({ id: o.value, name: o.text.trim() }));
    },
    async saveOne(kchId, score, prefs) {
      const zj = await this.probe(kchId);
      if (!zj || !zj.jxbjsList || !zj.pjzbxmModelTreeList) return { kchId, err: '指标拉取失败: ' + ((zj && zj.err) || 'no-indicators') };
      const hasSubjective = (zj.pjzbxmModelTreeList || []).some(tr => (tr.xspjList || []).some(yj => (yj.childXspjList || []).some(c => c.dtlx == '1')));
      if (hasSubjective) return { kchId, err: '该课含主观题模板，需人工处理' };
      const teachers = zj.jxbjsList.map(x => x.xm).join('/');
      const already = zj.jxbjsList.every(x => x.bfzpf != null);
      if (zj.tjzt == '1' || already) return { kchId, teachers, skip: true, tjzt: zj.tjzt };
      const p = this.build(zj, kchId, score, prefs);
      const resp = await this.post('/xspjgl/xskcpj_bcXskcpj.html', p);
      return { kchId, teachers, resp: resp.slice(0, 60) };
    },
    async submit(kchId, score, prefs) {
      const zj = await this.probe(kchId);
      const p = this.build(zj, kchId, score, prefs);
      const resp = await this.post('/xspjgl/xskcpj_tjXskcpj.html', p);
      return resp.slice(0, 100);
    },
    async verify(ids) {
      const out = [];
      for (const id of ids) {
        const zj = await this.probe(id);
        out.push({ id, tjzt: zj && zj.tjzt, scores: ((zj && zj.jxbjsList) || []).map(x => x.xm + ':' + (x.bfzpf == null ? 'null' : x.bfzpf)).join(', ') });
      }
      return out;
    }
  };
  return 'ok';
}
```

### Step 3 逐门保存

`evaluateScript` 调 `async () => { ... }`，对课程清单逐门 `await window.__pj.saveOne(id, '4.9', ['优秀','适中','中'])`。判定：

- 返回 `resp` 含 `保存成功` → 该门完成；
- 返回 `skip: true`（`bfzpf` 已有值或 `tjzt=='1'`）→ 之前已评，跳过；
- 其余（`保存失败`、`err`、网络异常）→ 记录并在最后统一处理（等 5–10 秒重试一次；仍失败则该门单独报告，**中止提交**）；
- 响应为 HTML/跳登录页 → 登录态失效，请用户重新登录后重跑 Step 2–3（已保存的课会被 skip，幂等）。

### Step 4 整体提交

全部门保存成功后，取任意一门课（通常是最后一门）执行 `submit`，期望返回 `评价提交成功！`。若返回失败且提示仍有未评课程：按提示课程补评后再提交一次。

### Step 5 全量核验

执行 `verify(全部课程ID)`：期望每门 `tjzt=1` 且每位教师分数非 `null`。核验未过的课程单独报告。

### Step 6 汇报

按课程出表：课程名 / 教师（拼盘课列全）/ 分数 / 状态；末尾给"评价已全部提交，可正常选课"的结论。不展示内部 ID、接口名与实现细节。

## 系统行为要点（踩坑记录）

- **一切走直接 fetch，不要用页面 UI 切课或点保存**。页面 `loadPjContent` 的 `$.ajax` 带有防重复守卫，快速连续操作会静默拦截（控制台报"已存在与当前请求路径和参数相同的请求且未完成"），导致表单停留在上一门课、随后保存因 `jxb_id` 不匹配而失败。
- **保存接口的载荷就是页面表单的扁平序列化**：`modelList[i].jxbjsList[j].bfzpf`（总分）+ 每教师 `zbList[n]`（教师级分项，`pjf` 取所选选项的 `pfdjdmxmb_id`）+ 课程级 `kczbList[n]` + 各树 `pjmbmcb_id` + `kch_id`。`ejJs/ejKc` 计数器**每棵树重置**。
- **状态字段**：`tjzt` -1=未评 / 0=已保存 / 1=已提交；`jxbjsList[].bfzpf` 为 `null` 表示未评。保存是幂等 upsert，重复保存无害。
- **分数规则**：>4.5 必须填全分项；5.0 会触发满分备注（≥30 字）校验——默认 4.9 是刻意选择。4.0–4.5 之间分项可留空（本 skill 仍全填，无副作用）。
- **拼盘课**：同一 `kch_id` 下 `jxbjsList` 有多位教师，载荷生成时对每位教师循环填充，天然覆盖。
- **课程清单顺序可能漂移**：会话中保存若干门后 `#kch_ids` 顺序会变化，务必以 `#kch_id` options 为全量清单并逐门幂等探测，不要按历史索引继续。
- **提交前置**：服务端要求全课程已保存才允许提交；提交调用需要带任意一门课的完整载荷（`kch_id` 为当前课程）。
- 数字题型（`ywdjxm=='0'`）：`pjf` 填该指标的最大分值 `pfdjdmxmModel.zdfz`；主观题模板（`dtlx=='1'`）暂不支持，代码会主动拦截并报告。

## 分发

把 `hzcu-course-evaluation/` 整个文件夹拷到对方机器的 `~/.qoder-cn/skills/` 下，重启会话或 `/skills reload` 后以 `/hzcu-course-evaluation` 调用。首次使用需对方本人登录一次统一身份认证。
