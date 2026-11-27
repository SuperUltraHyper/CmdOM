# CmdOM

Hold ⌘, shortcuts pop. For macOS.

Cmd-O-Matic (CmdOM) shows the menu shortcuts for the active macOS app. It runs on macOS 13 or later.

![CmdOM shortcut overlay](./sample.png)

## Installation and usage

1. Download `CmdOM-1.0.0.dmg`. Open the DMG, drag `CmdOM.app` to Applications, and launch it.
   If macOS says Apple cannot check CmdOM for malicious software, click **Done**. Go to **System Settings → Privacy & Security → Open Anyway**, then confirm.
2. Open the CmdOM menu bar menu to check **Accessibility** and **Input Monitoring**. Click each item to grant permission in System Settings. If CmdOM is missing from the list, add `CmdOM.app` from the location you launched it from. Quit and reopen CmdOM if macOS asks you to.
3. Hold either `⌘` key (default 0.55s). The overlay closes when you release Command or press another key as part of a shortcut.
4. To keep the overlay open after releasing Command, press `⌃⇧/` or choose **Show Current App Shortcuts** from the menu bar menu. Press the same shortcut or click the close button to dismiss it. With Input Monitoring enabled, you can also press `Esc`.
5. Hover over a shortcut row. If the menu command can be run, the row highlights and you can click it to run the command. For entries such as the default Apple menu shortcuts, use the displayed key combination when CmdOM cannot access the menu item.

The overlay shows available menu shortcuts exposed by the active app through the macOS Accessibility API. Shortcuts outside the menu and some items created only when a menu opens may be missing. The overlay appears on the display with the active window and uses the main display when there is no active window. When opened by holding `⌘`, the overlay stays visible for up to 45 seconds.

## Settings

Choose **Settings…** from the CmdOM menu bar menu or click the gear next to the overlay’s close button. If you hide the menu bar icon, reopen CmdOM from Finder or Spotlight to access Settings.

- **Appearance** lets you adjust background opacity, theme, and font size. Animations and the background follow the macOS **Reduce Motion** and **Reduce Transparency** settings, respectively.
- **Shortcuts** lets you enable or disable holding `⌘`, set the hold duration, and change the alternate shortcut. If CmdOM cannot register the new shortcut, it keeps the previous one.
- **General** lets you launch at login, hide the menu bar icon, control whether standard menus and the Apple menu appear, and check permission status. Choose the display with the active window, the display under the cursor, the main display, or a connected display. CmdOM uses the main display if the selected display is disconnected. A button opens System Settings when the login item needs approval.
- **Per App** lets you set the display and choose whether standard menus and the Apple menu appear for each app. Choose **Use General Settings** to follow the general setting for that option.

---
README_KR
---
# CmdOM

Cmd-O-Matic(CmdOM)은 현재 macOS 앱의 메뉴 단축키를 보여 주는 앱입니다. macOS 13 이상에서 실행됩니다.

## 설치와 사용

1. `CmdOM-1.0.0.dmg`를 내려받습니다. DMG를 열고 `CmdOM.app`을 응용 프로그램 폴더로 드래그한 뒤 실행합니다.
   Apple에서 CmdOM에 악성 소프트웨어가 있는지 확인할 수 없다는 경고가 뜨면 **완료**를 누릅니다. **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**를 선택한 뒤 확인합니다.
2. Mac 메뉴 막대의 CmdOM 아이콘에서 **손쉬운 사용**과 **입력 모니터링**의 ON/OFF 상태를 확인합니다. 각 항목을 클릭하고 시스템 설정에서 CmdOM을 허용합니다. 목록에 앱이 없으면 실행한 위치의 `CmdOM.app`을 추가합니다. macOS가 재실행을 요구하면 앱을 종료하고 다시 엽니다.
3. 왼쪽 또는 오른쪽 `⌘`를 길게 누릅니다(기본 0.55초). `⌘`를 놓거나 다른 키와 조합해 누르면 오버레이가 닫힙니다.
4. `⌘`를 놓은 뒤에도 목록을 열어 두려면 `⌃⇧/`를 누르거나 메뉴 막대에서 **현재 앱 단축키 보기**를 선택합니다. 같은 단축키나 오버레이의 닫기 버튼으로 닫습니다. 입력 모니터링이 켜져 있으면 `Esc`로도 닫을 수 있습니다.
5. 오버레이의 단축키 행에 마우스를 올리면 실행 가능한 메뉴 명령이 강조됩니다. 행을 클릭해 실행합니다. Apple 메뉴 기본값처럼 실행할 메뉴 항목을 읽을 수 없는 경우에는 표시된 키 조합을 사용합니다.

오버레이에는 현재 앱이 macOS 접근성 API에 공개하는 활성 메뉴 단축키가 표시됩니다. 메뉴에 없는 단축키나 메뉴를 열 때만 생기는 일부 항목은 표시되지 않을 수 있습니다. 화면은 활성 창이 있는 디스플레이에 표시됩니다. 활성 창을 찾을 수 없으면 메인 디스플레이에 표시됩니다. `⌘`를 눌러 연 오버레이는 최대 45초 동안 표시됩니다.

## 설정

메뉴 막대의 CmdOM 아이콘에서 **설정…**을 선택하거나 오버레이의 닫기 버튼 옆 톱니바퀴를 클릭합니다. 아이콘을 숨겼을 때는 Finder나 Spotlight에서 CmdOM을 다시 열면 됩니다.

- **모양**에서 배경 불투명도, 테마, 글자 크기를 조정합니다. 애니메이션과 배경은 각각 macOS의 **동작 줄이기**와 **투명도 줄이기** 설정을 따릅니다.
- **단축키**에서 `⌘` 길게 누르기, 누르고 있는 시간, 보조 단축키를 바꿉니다. 보조 단축키가 등록되지 않으면 기존 키 조합을 유지합니다.
- **일반**에서 로그인 시 실행, 메뉴 막대 아이콘 숨기기, 공통 메뉴와 Apple 메뉴의 표시 여부를 설정하고 권한 상태를 확인합니다. 디스플레이는 활성 창, 커서, 메인 디스플레이 또는 연결된 화면 중에서 선택합니다. 지정한 화면이 연결되어 있지 않으면 메인 디스플레이를 사용합니다. 로그인 항목에 승인이 필요하면 시스템 설정을 여는 버튼이 표시됩니다.
- **앱별**에서 앱을 추가하고 디스플레이와 공통·Apple 메뉴 표시를 개별적으로 지정합니다. **일반 설정 사용**을 선택하면 앱별 설정에 해당 항목을 저장하지 않습니다.
