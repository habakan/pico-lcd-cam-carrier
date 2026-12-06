# Rev E の発注と組み立て

[English](ORDERING.md)

Rev E のキャリア基板を JLCPCB に発注し、コネクタ4つをはんだ付けして組み立てる手順です。
ファームは [seedsigner-pico](https://github.com/habakan/seedsigner-pico) です。開発中なので signet か testnet で使ってください。

## 1. 基板を発注する

[hat-carrier/gerber/hat_carrier_rev_e_gerber.zip](hat-carrier/gerber/hat_carrier_rev_e_gerber.zip) をアップロードします。

この zip は、動作確認した基板を作ったときのファイルそのものです（2026-11-07 書き出し）。今の `main` の
`hat-carrier/hat_carrier.kicad_pcb` から書き出しても、日付以外は同じファイルになります（[確かめ方](#zip-の確かめ方)）。

| 項目 | 値 | 理由 |
|---|---|---|
| 層数 | 2 | |
| サイズ | 86.05 x 34.05 mm（zip から自動で読まれる） | |
| 板厚 | **1.6 mm** | ケースは 1.6 mm の基板で寸法を決めている。変えると高さがずれる |
| 表面処理 | どれでもよい。HASL で問題ない | 部品はすべて 2.54 mm ピッチのスルーホール |
| 最小配線幅 / ビア | 0.25 mm / 穴 0.3 mm | 標準の工程に収まる |
| 実装（PCBA） | 不要 | 下を参照 |

ほかは標準のままで構いません。

## 2. 部品

| 記号 | 部品 | 数 | 面 | 秋月電子 |
|---|---|---:|---|---|
| J1, J2 | 1x20 2.54 mm ピンソケット、高さ 8.5 mm | 2 | 裏 | [FH-1x20](https://akizukidenshi.com/catalog/g/g103077/) |
| J3 | 2x20 2.54 mm ピンヘッダ（オス） | 1 | 表 | [PH-2x20SG/RH](https://akizukidenshi.com/catalog/g/g100080/) |
| J4 | 2x10 2.54 mm ピンソケット、高さ 8.5 mm | 1 | 裏 | [FH-2x10SG](https://akizukidenshi.com/catalog/g/g100083/) |
| | Raspberry Pi Pico 2 H（ヘッダ付き） | 1 | 裏、J1/J2 に差す | [SC1632](https://akizukidenshi.com/catalog/g/g130982/) |
| | Waveshare 1.3inch LCD HAT | 1 | 表、J3 に差す | 見つからず |
| | Arducam B0070（OV7675） | 1 | 裏、J4 に差す | 見つからず |
| | M2.5 x 10 mm メス-メスのスペーサー、M2.5 x 5 mm なべねじ | 3 + 6 | | 見つからず |
| | ケース用 M2 x 25 mm なべねじ | 4 | | 見つからず |

秋月で見つからなかったものは、[BOM.md](BOM.md) の購入先（値段もこちら）か通販で探してください。M2.5 のスペーサーとねじはラズパイ用として売られているものが使えます。ケースの高さは 8.5 mm のソケットが前提で、背の低いソケットにするとケースが合いません。

## 3. コネクタは自分ではんだ付けする

動作確認した基板は手はんだで組みました。4つとも 2.54 mm ピッチのスルーホールなので普通のはんだごてで足り、工場実装は費用のわりに手間が減りません。また J4 はカメラのピン番号を合わせるためにソケットにピンヘッダのフットプリントを使っているので、工場に部品を当ててもらうと手で確かめる必要が出ます。

- **J3 は表**（HAT が載る面）、J1・J2・J4 は**裏**に付けます。
- J1/J2 は Pico を差した状態ではんだ付けすると、2列が平行にそろいます。
- はんだ付けの後、**J3 は全ピンを確かめてください**。動作確認した基板では、J3 の1ピンのはんだ不良で、バックライトは点くのに画面が映りませんでした。
- J4 の奇数列（1番ピン側）が基板の端に沿う列です。カメラはレンズが裏面の外を向くように差します。画像の上下はファームが直します。

## 4. 組み立てる

1. 表に3本のスペーサー（H1-H3）を裏からねじで留めます。ねじの頭が Pico とカメラの下に来るので、**Pico とカメラを差す前に**締めておきます。
2. HAT を J3 に差し、スペーサーにねじで留めます。
3. Pico 2 H を USB が基板の短辺側に来る向きで J1/J2 に、カメラを J4 に差します。
4. ファームを書き込みます（seedsigner-pico の README）。ケースを閉じる前に自己テストが通ることを確かめます。
5. ケースは [hat-carrier/3dprint/](hat-carrier/3dprint/README.md) にあります。

Pico の SWD コネクタはカメラから 3 mm しか離れていないので、SWD を使うときはカメラを外します。

## zip の確かめ方

```sh
K=kicad-cli   # KiCad 10
$K pcb export gerbers --no-x2 --subtract-soldermask \
  -l F.Cu,B.Cu,F.Silkscreen,B.Silkscreen,F.Mask,B.Mask,Edge.Cuts -o out/ hat-carrier/hat_carrier.kicad_pcb
$K pcb export drill --excellon-separate-th --generate-map --map-format gerberx2 -o out/ hat-carrier/hat_carrier.kicad_pcb
```

作成日時の行を除けば、`out/` のファイルはすべて zip の中身と一致します。
