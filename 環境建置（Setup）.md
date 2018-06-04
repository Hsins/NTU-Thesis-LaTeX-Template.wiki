以下內容介紹如何在電腦上設置 LaTeX 的編譯環境，主要的架構是將編譯環境、編輯器和文件瀏覽器進行連動：

`TeX Compiler` + `Editor` + `PDF Viewer`

其中：

- **TeX Compiler**：安裝發行版本（如：TeXLive /  MacTeX / MiKTex），基本上為了 CJK 字符而採用 XeLaTeX 進行編譯。
- **Editor**：此處使用 `Sublime Text 3` 配合 `LaTeXTools` 套件。
- **PDF Viewer**：此處使用 `Sumatra` / `Skim`

> 【補充】
> 
> 雖然其他的編輯器如 `Atom` 和 `Visual Studio Code` 亦具有不錯的 LaTeX 擴充套件，但他們皆採用 Electron 架構進行開發，因此內嵌的文件瀏覽器渲染速度並不夠快速，除非個人的電腦效能不錯，不然我不太推薦使用…

## 安裝 TeXLive / MacTeX

[TeXLive](https://www.tug.org/texlive/) 是由國際 TEX 用戶組（TEX Users Group, TUG）所整理和發布的套裝發行版，包含了 TeX 相關的常用套件、工具、文件、字型及多國語言支援。而針對 MacOS 作業系統，則提供了 TexLive 的重新發布版 [MacTeX](https://www.tug.org/mactex/)。

### Microsoft Windows
雖然 TeXLive 官方提供了由 Perl 所開發而成的[安裝程式](http://mirror.ctan.org/systems/texlive/tlnet/install-tl-windows.exe)，但此安裝方式必須在順暢的網路環境下進行，否則常常會出現錯誤。在此建議下載其映像檔（iso）後再行安裝。

1. 自較近的鏡像資源站下載[映像檔](http://mirror.ctan.org/systems/texlive/Images/)，以台灣來說通常會是[中央大學](ftp://ftp.ccu.edu.tw/pub/tex/systems/texlive/Images/)或是[元智大學](ftp://ftp.yzu.edu.tw/CTAN/systems/texlive/Images/)，在選單中選擇檔案最大的下載就是了。
    ![](https://i.imgur.com/lOoUvJF.png)

2. 下載完成後，若是 Microsoft Windows 8.1 以上系統，由於內建有虛擬光碟系統可以**滑鼠雙擊**或按下**右鍵使用檔案總管開啟**來掛載映像檔。
    ![](https://i.imgur.com/MLXiuqE.png)

3. 掛載後在開啟的資料夾中找到 `install-tl-advanced.bat` 文件，按下右鍵選擇**以系統管理員身分執行**。（建議安裝過程中可以先將防火牆關閉）
    ![](https://i.imgur.com/BcbVhZO.png)

4. 如果安裝程式執行正常會開啟 `install-tl` 視窗和一個 `Tex Live 2017 安裝` 視窗，基本上如下圖片所示進行下一步即可。唯獨在 **Step0２** 中的 `安裝 TeXworks 前端` 建議設定為**否**（因為介面很醜又很陽春，同樣是編輯器建議使用 Sublime Text）。

    **【Step01】** 跳出一個幹話框，建議你在安裝過程中關閉防毒軟體，反正按下 `Continue` 就是了。
    ![](https://i.imgur.com/jsJtghD.png)

    **【Step02】** 基本上的默認配置不用更動，但建議 `安裝 TeXworks 前端` 改為**否**。接著按下 `安裝 Tex Live`。
    ![](https://i.imgur.com/OdfG3fA.png)

    **【Step03】** 耐心等候所有的內容進行安裝。
    ![](https://i.imgur.com/Imz46F0.png)

    **【Step04】** 直到出現此畫面表示安裝完成！
    ![](https://i.imgur.com/O93NXOt.png)

### Mac OS
窮酸魯蛇買不起蘋果電腦沒辦法截圖寫這部分，不過根據官方網站上的表示應該只需要下載 [MacTeX.pkg](http://tug.org/cgi-bin/mactex-download/MacTeX.pkg) 進行安裝即可。

### Linux Distribution
基本上在 Linux/Unix 下建議開啟終端機（Terminal）使用命令行（Common Line）進行安裝。

1. 若已有安裝舊版本要進行更新，或是曾經安裝過程出錯，必須先清除舊有的檔案。
    ```shell
    rm -rf /usr/local/texlive/2016
    rm -rf ~/.texlive2017
    ```
2. 雖然說官方有提供 `.tar` 壓縮檔可以進行安裝編譯，但個人比較建議使用各大 Linux 發行版下的套件管理工具進行安裝，以下節錄常見的發行版及其命令：
    ```shell
    # Archlinux
    sudo pacman -S texlive-most texlive-lang
    
    # Ubuntu / Debian
    sudo apt-get install texlive-full
    
    # Fedora / CentOS
    sudo yum install texlive texlive-latex
    
    # OpenSUSE
    sudo zypper in texlive-latex texlive-cjk
    ```

3. 其餘內容可以參考[官方文檔](https://tug.org/texlive/doc/texlive-en/texlive-en.html)


## 安裝相關字體
安裝字體應該不用教吧…？

- [cwTeX Fonts](https://github.com/l10n-tw/cwtex-q-fonts-TTFs/releases)
- [王漢宗自由字體](https://www.dropbox.com/s/tw231utmoaa6oev/WT%20Fonts.rar?dl=0)

## 安裝 Sumatra / Skim / Evince
Sumatra、Skim 和 Evince 都是 PDF Viewer，使用他們的好處在於可以在編譯完 `.tex` 後根據所生成的 `tar.gz` 檔進行 **PDF 文檔與原始碼**的連動。

### Sumatra（For Microsoft Windows）
至[下載頁面](https://www.sumatrapdfreader.org/download-free-pdf-viewer.html)下載適合版本，基本上現在的電腦都是直接下載安裝 **64 Bit** 即可。接著**完成下面環境變數設置後**回到此處進行設定：

1. 按下 `Super` + `R` 鍵入 `cmd` 開啟命令提示字元（cmd.exe）後輸入：
    ```
    sumatrapdf.exe -inverse-search "\"C:\Program Files\Sublime Text 3\sublime_text.exe\" \"%f:%l\""
    ```

2. 點選左上角 `選單按鈕` - `設定值` - `選項`。
    ![](https://i.imgur.com/ka1xM67.png)


3. 在 `設定反向搜尋命令行` 下的指令列中輸入以下命令：
    ```
    "C:\Program Files\Sublime Text 3\sublime_text.exe" "%f:%l"
    ```
    ![](https://i.imgur.com/AvBJD3d.png)


### Skim（For Mac OS）
至[下載頁面](http://skim-app.sourceforge.net/)下載適合版本進行安裝。

### Evince（For Linux Distribution）
如果是 Gnome 的桌面環境應該已經預置安裝了，其他桌面系統可以安裝 `Okular`。由於 Linux 發行版本眾多，在此不贅述。

## 安裝 ImageMagick, Ghostscript

### Microsoft Windows
- 若是已安裝 MiKTeX 則不需要額外安裝 Ghostscript
- 若是已安裝 TeXLive 也不需要額外安裝 Ghostscript，但必須設置一下環境變數中的`path`。
    `<drive>:path\to\texlive\<year>\tlpkg\tlgs\bin`
- 至 ImageMagick 官方網站中的[下載頁面](http://www.imagemagick.org/script/download.php#windows)下載適合版本（基本上選`ImageMagick-7.0.6-0-Q16-x64-dll.exe`）進行安裝，過程中要勾選的選項如圖所示：
    ![](http://i.imgur.com/uED4ljD.png)

### Mac OS

在 Mac OS 下建議使用套件管理工具進行安裝，常用的有 `Homebrew` 和 `Mac Ports`，不同的套件管理工具參考下列命令行：

| Product | Package Manager | Command |
|:-:|:-:|:-|
|ImageMagick | Homebrew | brew install imagemagick |
|ImageMagick | Mac Ports | sudo port install ImageMagick |
|Ghostscript | Homebrew | brew install ghostscript |
|Ghostscript | Mac Ports | sudo port install ghostscript |

## 環境變數設定（For Microsoft Windows）

由於必須讓系統能夠直接開啟某些程式，因此必須將一些程式的安裝位置寫入系統的環境變數中，請參考下列步驟進行設定：

1. 開啟檔案總管，在`本機`上按下右鍵選擇`內容`。
    ![](https://i.imgur.com/aVlIqbi.png)

2. 於左方欄選擇`進階系統設定`。
    ![](https://i.imgur.com/KlWnOAv.png)

3. 於上方欄選擇`進階`後點選`環境變數`。
    ![](https://i.imgur.com/0eVa8P5.png)
    
4. 於下方系統變數欄中，找到 `Path` 點選後選擇點選`編輯`。
    ![](https://i.imgur.com/6Q1PwUL.png)

5. 確認下列位置存在於環境變數中，若沒有則點選`新增`將其加入系統變數中：
    ```shell
    # ImageMagick
    C:\Program Files\ImageMagick-7.0.5-Q16
    
    # SumatraPDF
    C:\Program Files\SumatraPDF
    
    # Sulime Text 3
    C:\Program Files\Sublime Text 3
    
    # TeXLive
    C:\texlive\2017\bin\win32
    
    # GhostScript
    C:\texlive\2017\tlpkg\tlgs\bin
    ```
    ![](https://i.imgur.com/6YUL7xi.png)

## 安裝 Sublime Text 3

### 軟體安裝

至官方網站中的[下載頁面](https://www.sublimetext.com/3)選擇適當版本進行安裝。

> 【補充】
> 
> Sublime Text 3 並不是免費軟體，但作者其實很好心讓免費版與付費版幾乎沒有功能上的差異，僅只是會跳出廣告框希望可以給他一點鼓勵。~~但實際上要找別人購買後的 License 還是很好找就是了…~~

### 套件安裝
1. **安裝 Sublime 套件管理工具**：安裝好 Sublime Text 3 執行，按下 `Ctrl` + `Shift` + `P` 鍵入 `inst` 選擇 `Package Control: Install Package` 按下 `Enter` 進行套件管理工具安裝。
    ![](https://i.imgur.com/6FzrSSq.png)

2. **安裝套件**：再次按下 `Ctrl` + `Shift` + `P` 鍵入 `inst` 選擇 `Package Control: Install Package`。輸入以下兩個套件進行安裝：
    - `LaTeXTools`
    - `LaTeX-cwl`

## 環境設定
安裝好後我們還必須做一些套件上的設定…

1. 於上方選單中選擇 `Perences` - `Package Settings` - `LaTeXTools` - `Settings - User`
    ![](https://i.imgur.com/JabYK6B.png)

2. 第一次設定時會先詢問是否要拷貝一份預設檔，選確認就是了。接著根據不同程式的安裝路徑和參數進行設定，最主要是 `Platform Settings` 部分，微軟作業系統下設定如下所示：

    ```yml
    // -----------------------
    // Platform settings: adapt as needed for your machine
    // -----------------------
        "windows": {
            // Path used when invoking tex & friends; "" is fine for MiKTeX
            // For TeXlive 2011 (or other years) use
            // "texpath" : "C:\\texlive\\2011\\bin\\win32;$PATH",
            "texpath" : "C:\\texlive\\2017\\bin\\win32;$PATH",
            // TeX distro: "miktex" or "texlive"
            "distro" : "texlive",
            // Command to invoke Sumatra. If blank, "SumatraPDF.exe" is used (it has to be on your PATH)
            "sumatra": "SumatraPDF.exe",
            // Command to invoke Sublime Text. Used if the keep_focus toggle is true.
            // If blank, "subl.exe" or "sublime_text.exe" will be used.
            "sublime_executable": "subl.exe",
            // how long (in seconds) to wait after the jump_to_pdf command completes
            // before switching focus back to Sublime Text. This may need to be
            // adjusted depending on your machine and configuration.
            "keep_focus_delay": 0.5
        },
    ```

3. 接著重開機後至 `Preferences` - `Package Settings` - `LaTeXTools` - `Check System` 進行系統測試檢查是否皆設定正常
    ![](https://i.imgur.com/E3Nj24K.png)

4. 倘若一切設定正常無誤，應如下圖所示中所有的`Status`皆顯示為`available`：
    ![](https://i.imgur.com/8yoDquk.png)

### 操作教學

- **編譯**：
    ```
    Ctrl + B：使用預設編譯方式文件編譯
    Ctrl + Shift + B：指定編譯方式進行文件編譯
    ```

- **一般環境補全（僅節錄常用）**
    ```tex
    # 鍵入 it 後按下 tab 鍵：
    \textit{}
    
    # 鍵入 bf 後按下 tab 鍵：
    \textbf{}
    
    # 鍵入 em 後按下 tab 鍵：
    \emph{}
    
    # 鍵入 tt 後按下 tab 鍵：
    \texttt{}
    
    # 鍵入 un 後按下 tab 鍵：
    \underline{}
    
    # 鍵入 beq 後按下 tab 鍵：
    \[
    
    \]
    
    # 鍵入 beqn 後按下 tab 鍵：
    \begin{equation}

    \end{equation}

    # 鍵入 bal 後按下 tab 鍵：
    \begin{align*}

    \end{align*}

    # 鍵入 baln 後按下 tab 鍵：
    \begin{align}

    \end{align}

    # 鍵入 bit 後按下 tab 鍵：
    \begin{itemize}
        \item 
    \end{itemize}

    # 鍵入 ben 後按下 tab 鍵：
    \begin{enumerate}
        \item 
    \end{enumerate}

    # 鍵入 i 後按下 tab 鍵：
    \item 
    ```

- **數學環境補全（僅節錄常用）**
    ```tex
    # 在數學環境下(被 $$ 框住的內容)
    # 鍵入 a 後按下 tab 鍵：
    \alpha
    
    # 鍵入 b 後按下 tab 鍵：
    \beta
    
    # 鍵入 g 後按下 tab 鍵：
    \gamma
    
    # 鍵入 d 後按下 tab 鍵：
    \delta
    
    # 鍵入 q 後按下 tab 鍵：
    \theta
    
    # 鍵入 l 後按下 tab 鍵：
    \lambda
    
    # 鍵入 m 後按下 tab 鍵：
    \mu
    
    # 鍵入 n 後按下 tab 鍵：
    \nu
    
    # 鍵入 s 後按下 tab 鍵：
    \sigma
    
    # 鍵入 t 後按下 tab 鍵：
    \tau
    
    # 鍵入 f 後按下 tab 鍵：
    \phi
    
    # 鍵入 w 後按下 tab 鍵：
    \omega
    
    # 鍵入 D 後按下 tab 鍵：
    \Delta
    
    # 鍵入 Q 後按下 tab 鍵：
    \Theta
    
    # 鍵入 L 後按下 tab 鍵：
    \Lambda
    
    # 鍵入 P 後按下 tab 鍵：
    \Pi
    
    # 鍵入 S 後按下 tab 鍵：
    \Sigma
    
    # 鍵入 W 後按下 tab 鍵：
    \Omega
    
    # 鍵入 cd 後按下 tab 鍵：
    \cdot
    
    # 鍵入 su 後按下 tab 鍵：
    \sum
    
    # 鍵入 lp 後按下 tab 鍵：
    \left(  \right)
    
    # 鍵入 lb 後按下 tab 鍵：
    \left[  \right]
    
    # 鍵入 lbr 後按下 tab 鍵：
    \left\{  \right\}
    
    # 鍵入 fra 後按下 tab 鍵：
    \frac{}{}  
    ```

- **搜尋 / 取代**
    ```
    Ctrl + F：搜尋
    Ctrl + H：取代
    Ctrl + F3：快速找到與反白內容相同的下一項
    ```

- **字體放大縮小**
    ```
    Ctrl + 滾輪
    Ctrl + =：放大
    Ctrl + -：縮小
    ```
- **相黏鍵**
    ```
    按下 Ctrl + l 放開後再按下 backspace：刪除編譯時的暫存檔
    ```
## 其他

### TeXLive 環境更新

```shell
# 利用 tlmgr 進行系統與套件更新
tlmgr update --all
tlmgr update --self

# 將上述命參數一次執行並加入強制條件避免衝突
tlmgr update --self --all --reinstall-forcibly-removed
```

### 解決 Windows 系統下因字體緩存導致的卡頓問題

如果**作業系統中所安裝字體有更動**，不論新增或減少，則在 XeLaTeX 進行編譯時會重新生成字體的緩存檔案。當然這種狀況也可能發生在套用的字體名稱錯誤使得 XeLaTeX 找不到字體的時候，最常見到的情況就是卡在 `eu1lmr.fd`。

1. **清空字體緩存**：是清空 TeXLive 安裝目錄下 　`~\texmf-var\fonts\cache` 資料夾的東西，以默認路徑來說，把下列路徑資料夾中內容全部刪除乾淨：
    ```shell
    C:\texlive\2017\texmf-var\fonts\cache
    ```

2. **刷新字體緩存**：於終端機中使用管理者權限（目的在於確保生成字體緩存的執行檔可以讀取上述資料夾）切換至 `~\bin\win32` 目錄下，執行 `fc-cache.exe` 來重新生成字體緩存，等到執行完成：
    ```shell
    # 進入目的資料夾
    cd C:\texlive\2016\bin\win32
    
    # 生成字體緩存
    fc-cache -r -v
    ```

## 參考資料
- [The TeX Live Guide](https://tug.org/texlive/doc/texlive-en/texlive-en.html)
- [LaTeXTools Document](http://latextools.readthedocs.io/en/latest/)
- [使用 Sublime Text 编写 LaTeX](http://tonghuashuo.github.io/blog/latex-with-sublime-text.html)
- [部署MAC上的Sublime Text+LaTex中文环境](http://www.readern.com/sublime-text-latex-chinese-under-mac.html)
- [解決 Windows 環境下 TexLive 編譯卡頓問題](https://hsins.github.io/2017/01/24/XeTeX-runs-Slow-on-Windows-Machine-due-to-eu1lmr/)