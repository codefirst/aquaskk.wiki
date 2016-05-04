一部のアプリケーションでは、AquaSKKによる日本語入力が正しく動作しない。 このようなアプリケーションのために互換性の設定を用意している。

### 設定画面

<img width="480" alt="preferences" src="https://cloud.githubusercontent.com/assets/9650/15000827/94945664-11cd-11e6-8c81-3a895b125f84.png">

### 互換性設定の意味
#### Bundle Identifier
互換性設定を有効にするアプリを指定する。 

ここで指定した文字列をBundle Identifierに含むアプリケーションに対して、互換性設定が有効になる。(前方一致)

#### 空文字挿入
文字を挿入する前に `\0` (空文字) を挿入する。

`l` (ASCII切り替え)などがそのまま入力されてしまうアプリケーションに対して有効であることがある。

#### 露払後確定
確定文字を挿入する前に、未確定文字を挿入する。

▽モードを経由しない入力モード(例: ひらかなモード)が動作しないアプリケーションに対して有効であることがある。

### 初期値
以下のPull requestの内容を初期値として持っている。

 * https://github.com/codefirst/aquaskk/pull/45
 * https://github.com/codefirst/aquaskk/pull/25
 * https://github.com/codefirst/aquaskk/pull/13