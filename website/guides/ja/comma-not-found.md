---
title: "CommaView が comma を見つけられない"
description: "ホームまたは Live View から始めます。ネットワークを切り替えてもペアリングは解除されません。まずネットワークと IP アドレスを確認します。"
topic: troubleshooting
order: 2
kind: fixes
lede: "ホームまたは Live View から始めます。ネットワークを切り替えてもペアリングは解除されません。まずネットワークと IP アドレスを確認します。"
parked: true
updated: 2026-12-26
needs:
  - title: "車の電源が入っている"
    text: "車の電源が切れていると comma はスリープします。車の電源を入れ、P レンジにしてください。"
  - title: "1 つのネットワーク"
    text: "スマートフォンが comma と同じ Wi‑Fi か、comma のテザリングにつながっていること。車内では：[車内で接続する](/ja/guides/connect-in-the-car#step-network)。"
steps:
  - id: home
    title: "ホームの表示を確認する"
    body: |
      スマートフォンが comma に接続できないと、ホームに **オフライン** と **再接続**、そして **接続できませんか？** のカードが表示されます：「お使いのスマートフォンを comma と同じ Wi-Fi か、comma のテザリングに接続しておく必要があります。車の電源が切れていると comma はスリープします。」

      両方を確認してから **再接続** をタップします。
    screen: home-cant-connect
    pins:
      - target: reconnect
        text: "**再接続**。"
      - target: cant-connect
        text: "**接続できませんか？** のカード。"
  - id: live-view
    title: "Live View では、待つか再試行する"
    body: |
      Live View は止まった理由を表示します。**この comma に接続できません** は、スマートフォンがネットワーク上で comma に接続できないことを意味します。comma が応答すると自動で再接続します。**再試行** ですぐにもう一度試せます。
    screen: phone-live-view-unreachable
    pins:
      - target: cant-reach
        text: "**この comma に接続できません**：Live View が止まった理由。"
      - target: retry
        text: "**再試行**。"
  - id: network
    title: "スマートフォンのネットワークを確認する"
    body: |
      スマートフォンの Wi‑Fi 設定を開き、comma と同じネットワーク（同じ自宅の Wi‑Fi、comma を参加させたスマートフォンのテザリング、または comma 自身のテザリング）に参加しているか確認します。

      - インターネットのない Wi‑Fi からモバイルデータに切り替えたスマートフォンは、comma に接続できません。もう一度参加させてください。
      - スマートフォンの VPN が通信を別の場所に送っていることがあります。オフにしてもう一度試してください。
      - テザリングによっては、接続したデバイス同士が通信できないものがあります。comma 自身のテザリングなど、別のネットワークを試してください。
      - iPhone と iPad では、CommaView がローカルネットワーク上のデバイスを探してよいかを iOS が尋ねます。許可しなかった場合は、「設定」アプリで CommaView の **ローカルネットワーク** をオンにしてください。
    note: "スマートフォンの Wi‑Fi とテザリングの設定画面は、スマートフォンごとに見た目が異なるため載せていません。"
  - id: address
    title: "comma のアドレスを確認する"
    body: |
      comma は別のネットワークに参加したときや、ルーターが新しいアドレスを割り当てたときに、アドレスが変わります。CommaView はネットワーク上で comma を見つけると自動で見つけ直しますが、見つからない場合はアドレスを自分で保存してください。

      comma の **デバイス設定** を開き、**名前とアドレス** で IP アドレスを編集します。comma 自身のテザリングでは **192.168.43.1** です（どの comma でも同じです）。それ以外のネットワークでは、comma の **設定 › ネットワーク** に表示されるアドレスです。comma four では Wi‑Fi ボタンのネットワーク名の下、comma 3X では **詳細設定** の下にあります。**保存** をタップします。
    screen: device-name-address
    pins:
      - target: comma-ip
        text: "comma の IP アドレス。"
      - target: save
        text: "**保存**。"
  - id: add
    title: "接続を確認する"
    body: |
      ホームで comma が **接続済み** と表示され、**Live View を開く** で映像が開きます。
    note: "アドレスを入力すれば接続できるのに comma が自動で表示されない場合は、ネットワークが CommaView の検出を隠しています。それで問題ありません。大事なのはアドレスです。"
  - id: pair
    title: "招待が必要な場合"
    body: |
      このスマートフォンに鍵が必要な場合は、ペアリング済みのスマートフォンで[招待を表示](/ja/guides/another-phone#step-show-invitation)し、この端末で[QR コードをスキャン](/ja/guides/another-phone#step-add-comma)します。ペアリング済みの端末がない場合は[初期設定](/ja/guides/setup#step-choose-comma)に進みます。
      [招待のトラブルシューティング](/ja/guides/another-phone#fixes)
check: "ホームで comma が **接続済み** と表示され、**Live View を開く** で映像が開きます。"
fixes:
  - q: "「この comma に接続できません」"
    a: "スマートフォンは comma と同じ Wi‑Fi か、comma のテザリングにつながっている必要があります。comma が応答すると Live View が再接続します。ネットワーク（[ステップ 3](#step-network)）と comma のアドレス（[ステップ 4](#step-address)）を確認してください。"
  - q: "「CommaView が応答しません」"
    a: "comma は応答していますが、その上の CommaView が応答していません。comma 上で再起動中の可能性があり、戻ってくると Live View が再接続します。続く場合は、停車中に comma を再起動してください。"
  - q: "「この comma から映像が届きません」"
    a: "応答はありますが、映像が戻ってきませんでした。再試行するか、戻って comma を確認してください。openpilot がまだ起動中の可能性があります。"
  - q: "「Live View は別のデバイスで開かれています」"
    a: "[Live View の問題を解決する](/ja/guides/live-view#fixes)"
  - q: "「comma が時間内に応答しませんでした。」"
    a: "接続が弱いか混雑しています。スマートフォンが comma の Wi‑Fi かテザリングにつながっていることを確認し、できれば comma に近づいてから再試行してください。"
  - q: "「comma が接続を拒否しました。comma 上で CommaView が再起動中の可能性があります。」"
    a: "戻ってくるまで少し待ってから、再試行してください。"
  - q: "「車のデータが届きません」"
    a: "[Live View の問題を解決する](/ja/guides/live-view#fixes)"
  - q: "「この comma のランタイムをアップデート」または「CommaView をアップデート」"
    a: "このアプリと comma のランタイムのバージョンが離れすぎていて、通信できません。表示された方をアップデートしてください。ランタイムならデバイス設定から（[ランタイムをアップデートする](/ja/guides/update-runtime)）、アプリならアプリを。"
  - q: "「保存した comma を読み取れません」"
    a: "このスマートフォンに保存された comma を読み取れなかったため、何も表示されていません。削除はされていません。もう一度試すか、**最初からやり直す** で各 comma をもう一度ペアリングしてください。古い一覧は少なくとも 90 日間保持されます。"
related: [connect-in-the-car, setup-troubleshooting, another-phone]
---

## CommaView が comma を見つけるしくみ

- **検出** は、スマートフォンのネットワーク上で CommaView を動かしている comma を見つけるので、アドレスを入力する必要がありません。ブロックするネットワークもあります。
- **アドレス** は、CommaView が接続する先です。検出が使えるかどうかに関係なく、入力すれば接続できます。
- **ペアリング** は、短時間有効なコードで、スマートフォンに comma 用の専用の鍵を渡します。検出とペアリングは別のものです。スマートフォンから接続できる comma でも、ペアリングは必要です。
- **保存した comma** は、アドレスだけでなく固有の ID で識別されます。そのため、新しいアドレスで見つかると CommaView が保存されたアドレスを更新します。

## 安全のために

ネットワークの確認とペアリングは停車中に行ってください。運転中に CommaView を操作しないでください。
