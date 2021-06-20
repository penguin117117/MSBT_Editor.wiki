# MSBTファイルフォーマット
この項目ではSMG2で使用される<br>
MSBTファイルの読み方について解説します。<br>
## MSBTヘッダー
MSBTヘッダーは0x20バイトで構成されています。<br>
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

#### ラベルインデックス？とラベルオフセット値
この項目では、エントリーサイズ×8byte 分のデータが書き込まれます。<br>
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
<td>ラベルインデックス？</td>
</tr>
<tr>
<td>0x04</td>
<td>LBL1オフセットからラベルまでの距離</td>
</tr>
</tbody>
</table>
