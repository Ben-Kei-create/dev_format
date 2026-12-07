# SwiftUI の Liquid Glass(iOS 26 以降の標準の素材)

確認日: 2026-12-07。出典(Apple 公式):
- Liquid Glass の概要 https://developer.apple.com/documentation/technologyoverviews/liquid-glass
- 採用の手引き https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass
- カスタムの View に使う https://developer.apple.com/documentation/swiftui/applying-liquid-glass-to-custom-views
- `glassEffect(_:in:)`(iOS / iPadOS / macOS / tvOS / watchOS 26.0 以降) https://developer.apple.com/documentation/swiftui/view/glasseffect(_:in:)
- (公式のサンプル: Landmarks。HIG の該当ページも読む)

## 基本方針(既定)
1. **標準の部品を使い、最新の Xcode / SDK でビルドする**。バー、シート、ポップオーバー、コントロールは、自動で Liquid Glass になる(公式)。
2. **ナビゲーションとコントロールの層に使う。コンテンツには使わない。** 素材は「操作の層」で、下のコンテンツに焦点を当てる(公式)。
3. **独自の背景を減らす**: ツールバー、タブバー、分割ビューなどの独自の背景・効果は、システムの効果(スクロール端の効果など)を邪魔する。外して、システムに任せる(公式)。
4. **使いすぎない**。ガラス同士を重ねない。コントロールを詰め込まない。標準の余白を使う(公式)。
5. **色は控えめに**: 色はコントロール・ナビゲーションでは慎重に。使うなら、システムカラーか、ライト/ダークと「コントラストを上げる」の各版を持つ色(公式)。
6. **アクセシビリティ**: 「透明度を下げる」「動きを減らす」で効果が変わる。標準部品は自動で追従。**カスタムの要素・色・アニメーションは、各設定で必ずテスト**(公式)。

## カスタムの View に使う(公式の例から)
```swift
Text("Hello").padding().glassEffect()                                  // 既定(regular、カプセル形)
Text("Hello").padding().glassEffect(in: .rect(cornerRadius: 16))       // 形を変える
Text("Hello").padding().glassEffect(.regular.tint(.orange).interactive()) // 色味 + 触れたら反応
```
- 複数のガラスは **`GlassEffectContainer(spacing:)` で囲む**(描画性能が最良になり、形が溶け合う・変形できる)。コンテナの spacing が大きいほど、早く溶け合う。
- 溶け合う形は `glassEffectUnion(id:namespace:)`、画面遷移での変形は `glassEffectID(_:in:)` + `@Namespace` + `withAnimation`(公式の例どおり)。
- ボタンは `.buttonStyle(.glass)`。
- **性能**: コンテナを作りすぎる、コンテナの外で多数の効果を使うと、性能が落ちる。**画面に同時に出すガラスを減らす**(公式)。

## このフォーマットでの追加ルール
- **最低対応 OS**: `glassEffect` は iOS 26 以降。古い OS に対応するなら、`#available(iOS 26, *)` で分岐し、古い OS では通常の素材(`.ultraThinMaterial` など)にする(**一般知識。公式での確認は、使う時に**)。「26 以降のみ」と決めてよいかは、オーナーに質問する(対応する利用者が減る)。
- **同型リスク(4.3)**: 標準のガラスのままだと、他のアプリと同じ見た目になる。**差は、ガラスの外**(Era / Voice、色、文字、アイコン、内容、動き)で作る。ガラスを「見た目の主役」にしない。
- **アプリアイコン**: 公式は、レイヤーで作り、マスクやぼかしはシステムに任せる。**アイコンの書き出しは行わない**(このフォーマットの方針)。ChatGPT へのアイコン用プロンプトでは、「単純な塗りと半透明の重なりの図形、レイヤー分け可能な構成、マスク・ぼかしは入れない」を条件にする(`modes/icon_prompt.md`)。Icon Composer で、オーナーが組む。
- **Web 側(公開ページ)**は `core/philosophy/design_references.md` の Liquid Glass UI(Web 部品)。ネイティブとは別物で、コードは共有できない。
- 実機で確認する: 「透明度を下げる」「動きを減らす」「コントラストを上げる」、ダークモード、Dynamic Type。
