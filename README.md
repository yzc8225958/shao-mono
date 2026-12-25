# 梢 Mono · Shao Mono

一款原创的等宽编程字体：结构是主体，笔锋只是点缀。

![梢 Mono](specimen.png)

## 设计理念

字的好看先在架子，再在笔画。梢 Mono 借书法的结字法来搭架子：

- **中宫同框**：每个字装进同一个框，直笔贴边，圆笔略出，看起来一样大。
- **一字一主笔**：每个字只让一笔舒展出去，比如 f 的顶钩、l 的弯尾、k 的右腿，其余都收住。
- **上紧下松**：字内的分割偏上，下面开阔，字站得稳。
- **重心居中**：墨的重量落在格子中间，一行字不东倒西歪。

笔锋只在笔画两头轻轻一点：起笔一个小锋，收笔一道斜切。全部拿掉，字照样立得住。

符号和字母用同一支笔，括号、尖号、运算符的端头和转角都照字母的方式处理。连写也不另造符号，只把该连的笔连上：`->` 是横接进尖里，`<>` 是两个尖号的臂相接。

Bold 也从同一套规则生成：每类笔画按自己的比例加粗，笔画之间的白不加，所以字腔不会被吃掉。

## 特性

- Regular 和 Bold 两个字重
- 95 个 ASCII 字符，加 16 个常用符号，每个正好占一格：`← ↑ → ↓ ↔ ↕ × ÷ ± − ≤ ≥ ≠ ≈ — …`
- 21 个编程连写，连上后仍占原来的格数，光标和对齐不受影响：

  ```text
  ->  <-  =>  -->  <--  <->  ==>  <=>  <=<  >=>
  <>  <|  |>  <|>  :=  ==  ===  !=  !==  <=  >=
  ```

- 10–24 号的字宽自动落在整数像素上（VS Code、浏览器中生效），同一个字母不会忽虚忽实

## 安装

下载 [ShaoMono-Regular.ttf](ShaoMono-Regular.ttf) 和 [ShaoMono-Bold.ttf](ShaoMono-Bold.ttf)，两个都装上：macOS 双击安装，Windows 右键选“安装”。装了 Bold，终端和编辑器显示粗体时才会用它，而不是由系统把 Regular 描粗。

VS Code 的 `settings.json`：

```json
"editor.fontFamily": "'Shao Mono', monospace",
"editor.fontLigatures": true
```

其他编辑器在字体设置里选 Shao Mono，并打开连写（ligatures）。

## English

Shao Mono is an original monospaced font for code. Its shapes come from the structural rules of Chinese calligraphy (one consistent frame, one expressive stroke per letter, a tight top and an open bottom, a centred weight) rather than from decoration. Symbols are drawn with the same pen as the letters, and the 21 ligatures only join strokes that already exist. It comes in Regular and Bold; the Bold is generated from the same rules, thickening each kind of stroke by its own ratio while leaving the space between strokes alone, so counters stay open.

## 许可 · License

[SIL Open Font License 1.1](OFL.txt)
