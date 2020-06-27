## Atomic Design
AtomsとMoleculesはdaizu-online-judgeに特化した機能は入れないでOrganismsに入れる.

- Atoms
  - htmlタグに相当するやつ
  - それ以上機能として分解できないくらいのやつ
- Molecules
  - Atomsを2つ以上くっつけたやつ
- Organisms
  - AtomsとMoleculesで作ったコンポーネント
  - dojに特化した機能はここで作る
  - reduxとかとのやり取りが出来る
  - presentaionとcontainerのコンポーネントがある
- Templates
  - ワイヤーフレームっぽいやつをAtoms, Molecules, Organismsで作ったやつ
  - useAuth0はここでやる
  - 骨格のみ
- Pages
  - SPAなので1つだけ
  - App.jsがそれに相当する

### 参考にした文献
- google「Atomic Desing」🔍
- https://www.atmarkit.co.jp/ait/articles/1702/28/news017_2.html

## re-ducks
- google「re-ducks」🔍
- https://noah.plus/blog/021/
- https://github.com/alexnm/re-ducks