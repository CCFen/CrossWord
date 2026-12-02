# 关卡数据 / Puzzle Data（分块 + 音标）

游戏按难度读取 `assets/levels/puzzles_level_<N>.json`，`N` 为 1–9：

| N | 难度 | 文件名 |
|---|---|---|
| 1 | 小学 | `puzzles_level_1.json` |
| 2 | 初中 | `puzzles_level_2.json` |
| 3 | 高中 | `puzzles_level_3.json` |
| 4 | 大学四级 | `puzzles_level_4.json` |
| 5 | 大学六级 | `puzzles_level_5.json` |
| 6 | 专四 | `puzzles_level_6.json` |
| 7 | 专八 | `puzzles_level_7.json` |
| 8 | 雅思 | `puzzles_level_8.json` |
| 9 | 托福 | `puzzles_level_9.json` |

缺哪个文件，难度选择页里点进去会提示数据缺失，不影响其他难度。

## 文件结构

```json
{
  "level": 1,
  "level_name": "小学",
  "max_grid_size": { "width": 11, "height": 17 },
  "total_words_in_level": 807,
  "total_puzzles": 81,
  "puzzles": [
    {
      "puzzle_id": 1,
      "new_words_count": 10,
      "words": [
        {
          "index": 0,
          "word": "CLEANED",
          "display_word": "cleaned",
          "trans": ["打扫"],
          "placement": { "x": 6, "y": 9, "isHoriz": false }
        }
      ],
      "grid": [
        { "x": 6, "y": 9, "char": "C" }
      ],
      "gridBounds": { "minX": 0, "maxX": 10, "minY": 0, "maxY": 13 }
    }
  ]
}
```

## 坐标与方向

- 原点在**左下角**，`x` 向右递增，`y` 向上递增，取值从 0 开始。
- `placement.x / y`：单词**第一个字母**所在的格子。
- `isHoriz = true`：横向，从左往右，`x` 递增。
- `isHoriz = false`：纵向，**从上往下**，`y` 递减。
- **标准棋盘固定为 11 列 × 17 行**：`x` 取 0–10，`y` 取 0–16。
- `gridBounds`：该关内容的实际包围盒，仅用于校验；游戏不再按它缩放棋盘。
- `grid`：所有有效格子的 `x / y / char`，交叉格已合并。游戏会用 `words` 重新推导横竖归属，`grid` 主要用于校验。

## 游戏如何使用这些数据

1. 所有关卡统一使用 11×17 棋盘，按屏幕自适应缩放并居中；内容的坐标直接落在棋盘上（原点左下角，顶部不足 17 行时上方留空）。
2. 遍历 `words`，按 `placement` 把字母填进格子：
   - 同一个字母交叉的格子会同时属于一个横向词和一个竖向词；
   - **交叉格自动变成待填空格**，玩家点击后查看横/竖释义并填入字母。
3. `word` 可以包含空格（如 `"COMPUTER ROOM"`），空格不占格子；其他非字母字符同样跳过。
4. `trans` 取第一个释义；多个释义用 `；` 连接显示。
5. 所有空格填对即过关；最后一关之后回到第 1 关循环。

## 校验

```bash
python level-tools/validate_levels.py assets/levels
```

会检查：坐标是否越界、同格字母是否冲突、同方向是否重叠、`grid` 与 `words` 是否一致、交叉格数量是否足够。

## 给外部生成器的要求

- 每个单词的 `word` 用大写；`trans` 至少一个中文释义。
- 单词只能通过相同字母交叉，同一格不能出现两个不同字母。
- `grid` 必须覆盖所有单词字母，空格用 `" "` 保留，交叉格只出现一次。
- `gridBounds` 要覆盖所有格子，`minX/minY` 为 0。
- 建议每关 8–14 个词、至少 6 个交叉格。


## 分块结构

```
assets/levels/level_<难度>/chunk_001.json   前 100 关（随包体预加载）
assets/levels/level_<难度>/chunk_002.dat    第 101-200 关（按需下载）
...
assets/levels/level_<难度>/chunk_100.dat    第 9901-10000 关
```

- 每块 100 关，globalLevel 1..10000
- 游戏只预加载 chunk_001；进入第 101 关时下载 chunk_002，以此类推
- `.dat` 只是同内容换扩展名，避免被启动预加载

## 音标与发音

`words` 中新增：

```json
"usphone": "'fɔrɪst",
"ukphone": "'fɒrɪst"
```

游戏会在释义窗口显示 `美 /.../` 和 `英 /.../`，并提供「听」按钮。音频路径：

```
assets/audio/us/word_<单词小写、空格换下划线>.ogg
assets/audio/uk/word_<单词小写、空格换下划线>.ogg
```

音频按需下载，不随包体预加载。
