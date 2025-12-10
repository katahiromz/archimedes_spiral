# archimedes_spiral

## 概要

JavaScriptで「アルキメデスのらせん」を描きます。

<img src="img/screenshot.png" alt="[スクリーンショット]" />

## コード

```js
/**
 * 点列を結んで折れ線パスを作成します。
 *
 * 注意: この関数はパスを作るだけで ctx.beginPath()/ctx.stroke()/ctx.fill() は行いません。
 * 呼び出し元で beginPath() を呼び、必要に応じて stroke() / fill() を行ってください。
 *
 * @param {CanvasRenderingContext2D} ctx - 描画先の 2D コンテキスト
 * @param {Array<{x:number,y:number}>} points - 頂点配列（各要素は {x, y}）
 */
const drawPolyline = (ctx, points) => {
    for (let i = 0; i < points.length; ++i) {
        let pt = points[i];
        if (i == 0)
            ctx.moveTo(pt.x, pt.y);
        else
            ctx.lineTo(pt.x, pt.y);
    }
};

/**
 * 指定領域内にアルキメデスのらせん（r = a * θ）を近似し描画します。
 *
 * 概要:
 * - 描画領域をクリップして背景を塗り、中心を領域中心に移動してかららせんを描く。
 * - らせんは角度を delta_theta だけ刻みながら r = a * theta で点を生成し、
 *   点列を折れ線で近似して stroke します。
 * - ctx.save()/ctx.restore() を使って描画状態（transform や clip 等）を元に戻します。
 *
 * @param {CanvasRenderingContext2D} ctx - 描画先の 2D コンテキスト
 * @param {number} x - 描画領域の左上 x 座標
 * @param {number} y - 描画領域の左上 y 座標
 * @param {number} width - 描画領域の幅
 * @param {number} height - 描画領域の高さ
 * @param {number} [a=6] - アルキメデスらせんのスケール係数（r = a * θ）
 * @param {number} [delta_theta=0.1] - 角度刻み（ラジアン）。小さくすると滑らかになるが計算量が増える
 * @param {string} [foreColor="black"] - 線の色（strokeStyle）
 * @param {string} [bgColor="white"] - 背景色（領域を塗りつぶす色）
 */
const drawArchimedesSpiral = (ctx, x, y, width, height, a = 6, delta_theta = 0.1, foreColor = "black", bgColor = "white") => {
    ctx.save();

    // クリッピングする
    ctx.beginPath();
    ctx.rect(x, y, width, height);
    ctx.clip();

    // 背景を塗りつぶす
    ctx.beginPath();
    ctx.fillStyle = bgColor;
    ctx.fillRect(x, y, width, height);

    // 中心点に座標変換する
    let cx = x + width / 2, cy = y + height / 2;
    ctx.translate(cx, cy);

    // 画面の大きさを考慮する。
    let minxy = Math.min(width, height), maxxy = Math.max(width, height);

    // アルキメデスのらせんの曲線を線分で近似し頂点を配列に格納する。
    let points = []
    for (let theta = 0; ; theta += delta_theta) {
        // 公式通り計算する
        let r = a * theta;
        if (r >= maxxy / 2 * Math.sqrt(2)) {
            break; // 半径が大きすぎる場合は打ち切る
        }
        // 頂点を計算する
        let x0 = r * Math.cos(theta), y0 = r * Math.sin(theta);
        points.push({x: x0, y: y0});
    }

    // 実際に線を描く
    ctx.lineWidth = 5;
    ctx.beginPath();
    drawPolyline(ctx, points);
    ctx.strokeStyle = foreColor;
    ctx.stroke();

    ctx.restore();
};
```
