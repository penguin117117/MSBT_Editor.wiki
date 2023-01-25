# MSBTファイルフォーマット
この項目ではSMG2で使用される<br>
MSBTファイルフォーマットについて解説します。<br>
## MSBTヘッダー
MSBTヘッダーは下記の様な0x20バイトで構成されています。<br>
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x08</td>
<td>MsgStdBn</td>
</tr>
<tr>
<td>0x02</td>
<td>0xFEFF固定「ここでTXT2セクションの文字エンコーディング方式が決まる？」</td>
</tr>
<tr>
<td>0x02</td>
<td>0x0000固定</td>
</tr>
<tr>
<td>0x02</td>
<td>0x0103固定</td>
</tr>
<tr>
<td>0x02</td>
<td>0x0003固定</td>
</tr>
<tr>
<td>0x02</td>
<td>0x0000固定</td>
</tr>
<tr>
<td>0x04</td>
<td>ファイルサイズ</td>
</tr>
<tr>
<td>0x0A</td>
<td>すべて0固定</td>
</tr>
</tbody>
</table>

<br>

## LBL1セクション
このセクションでは主にラベルの制御をしています<br>
#### LBL1ヘッダー情報
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x04</td>
<td>LBL1</td>
</tr>
<tr>
<td>0x04</td>
<td>セクションサイズ(LBL1オフセットからパディングの間のバイト数)</td>
</tr>
<tr>
<td>0x08</td>
<td>すべて0固定(Int32×2)</td>
</tr>
<tr>
<td colspan="2">LBL1オフセット「0x30」(現在地)</td>
</tr>
<tr>
<td>0x04</td>
<td>エントリーサイズ0x00000065または0x00000066</td>
</tr>
</tbody>
</table>

### ハッシュスキップ数とラベルオフセット値
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x04</td>
<td>ハッシュスキップ数</td>
</tr>
<tr>
<td>0x04</td>
<td>LBL1オフセットからラベルまでの距離</td>
</tr>
</tbody>
</table>
この項目では、エントリーサイズ×8byte 分のデータが書き込まれます。<br>
ハッシュスキップ数は、ハッシュ値順に並べた際に<br>
同じハッシュ値の場合はオフセット値の書き込みがスキップされます。<br>
その時にスキップされる数に1を加算します。<br>
書き込む数(同じラベルの値を複数書き込む)はハッシュ値を元に計算されます。<br>
ハッシュ値の導出は下記のGithubの計算方法を使用。<br>

[ハッシュ値の計算式の参照元](https://github.com/IcySon55/3DLandMSBTeditor)<br>
ファイルを書き込む際にハッシュ値が必要になります。<br>

``` csharp
public static uint MSBT_Hash(string label, int num_slots) {
            uint hash = 0;
            foreach (char c in label) {
                hash *= 0x492;
                hash += c;
            }
            return (hash & 0xFFFFFFFF) % (uint)num_slots;
        }
```

labelには後述する項目のラベルテキストを入れます。<br>
num_slotsにはエントリーサイズを入れます。<br>
これによりハッシュ値を導出することが出来るので。<br>
全てのラベルテキストのハッシュ値を求めて<br>
昇順に並べ替えます。その後その値を用いて<br>
最初の値は((ハッシュ値+1個分)×8)のデータを書き込みます。<br>
二個目以降の値は((現在のハッシュ値-ひとつ前のハッシュ値)×8)となります。<br>
全て書き込んでもエントリー数に到達しない場合は<br>
残りの足りない場所に0x00000000と<br>
パディングまでのオフセット値(Int32=4Byte)を<br>
エントリー数に到達するまで書き込みます。<br>

#### ラベルテキストとリストインデックス
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x01</td>
<td>テキスト数</td>
</tr>
<tr>
<td>上記テキスト数</td>
<td>ラベルテキスト(このテキストはハッシュ値を元に並べ替えされます)</td>
</tr>
<tr>
<td>0x04</td>
<td>リストインデックス</td>
</tr>
</tbody>
</table>

#### パディング
パディングは下記の式で求めてます

``` C#
public static void Padding_Writer(BinaryWriter bw, long bw_pos)
        {
            int i = 0;
            byte[] pad = StringToBytes("ABABABABABABABABABABABABABABABAB");
            for (long k = bw_pos; (k % 16f) != 0; k++)
            {
                bw.Write(pad[i]);
                i++;
            }
        }
```

<br>

## ATR1セクション
このセクションは下記の三項目で構成されています。
1. ATR1ヘッダー
2. 各エントリーに対する属性データの一覧
3. 特殊な文字列情報の保持

### ATR1ヘッダー
ATR1のヘッダー情報は下記の様に構成されています。
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x04</td>
<td>ATR1(ASCII)</td>
</tr>
<tr>
<td>0x04</td>
<td>このセクションのサイズ(byte)</td>
</tr>
<tr>
<td>0x04</td>
<td>不明1</td>
</tr>
<tr>
<td>0x04</td>
<td>不明2</td>
</tr>
<tr>
<td>0x04</td>
<td>エントリーの数</td>
</tr>
<tr>
<td>0x04</td>
<td>各エントリーのサイズ(byte)</td>
</tr>
</tbody>
</table>

<br>

### 各エントリーに対する属性データの一覧

各エントリーに対する属性データの一覧は下記の様に構成されています。<br>
※これらはエントリーの数だけ取得されます。

<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x01</td>
<td>サウンドID</td>
</tr>
<tr>
<td>0x01</td>
<td>シンプルカメラタイプ</td>
</tr>
<tr>
<td>0x01</td>
<td>ダイアログタイプ</td>
</tr>
<tr>
<td>0x01</td>
<td>ウィンドウタイプ</td>
</tr>
<tr>
<td>0x02</td>
<td>イベントカメラID</td>
</tr>
<tr>
<td>0x01</td>
<td>メッセージエリアID</td>
</tr>
<tr>
<td>0x01</td>
<td>不明(星船マリオのパマタリアンでのみ使用される)</td>
</tr>
<tr>
<td>0x04</td>
<td>特殊テキストへのオフセット値</td>
</tr>
</tbody>
</table>

### 特殊な文字列情報の保持

この項目は、特殊なテキストを保持するためのセクションです。<br>
私の調べでは、この特殊なテキストは星船マリオのキノピオのみで使用されています。<br>

<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tr>
<th>0x02 ~ 文字数×2</th>
<th>文字数に応じます最少はNull末端の2バイト分(0x0000)</th>
</tr>
</table>

バイトサイズが固定出ない理由は文字数によって変わるからです。<br>
文字エンコード方式はUTF16のビッグエンディアンです。<br>
その為 **_(文字数 × 2) + 2(Null末端分のバイト数)_** となります。<br>

## TXT2セクション
このセクションは下記の2項目で構成されています。
1. TXT2ヘッダー
2. 各エントリーの文字列情報へのオフセット
3. 各エントリーの文字列情報

### TXT2ヘッダー

<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x04</td>
<td>TXT2(ASCII)</td>
</tr>
<tr>
<td>0x04</td>
<td>このセクションのサイズ</td>
</tr>
<tr>
<td>0x04</td>
<td>不明1</td>
</tr>
<tr>
<td>0x04</td>
<td>不明2</td>
</tr>
<tr>
<td>0x04</td>
<td>エントリー数</td>
</tr>
</tbody>
</table>

### 各エントリーの文字列情報へのオフセット
<table>
<thead>
<tr>
<th>バイト数</th>
<th>内容</th>
</tr>
</thead>
<tbody>
<tr>
<td>0x04</td>
<td>オフセット値</td>
</tr>
</tbody>
</table>