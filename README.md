# FateVsTouhou

## 면책사항

- 이 게임은 팬이 만든 비공식 팬게임입니다
- Fate 시리즈(TYPE-MOON)·동방 Project(상하이 앨리스 환악단) 등 원작의 공식 제작사·권리자와 관계없습니다
- 캐릭터·이름·설정·그림·음악 등의 권리는 각 원작자와 권리자에게 있습니다
- 같이 들어 있는 다른 플러그인(Paper·BetterModel·FastAsyncWorldEdit·SkinsRestorer 등)의 권리는 각 제작자에게 있습니다
- 마인크래프트 공식 제품이 아니며 Mojang·Microsoft와 관계없습니다
- 무료로 배포하는 비영리 게임입니다
- 운영자는 돈·아이템 같은 금품을 요구하지 않으며 후원도 받지 않습니다
- 운영자라며 돈이나 계정 정보를 요구하는 사람은 사칭이니 응하지 마세요
- 있는 그대로 제공합니다. 설치·업데이트·실행 중에 생긴 문제(파일·월드·PC)는 책임지지 않습니다 [업데이트는 파일을 덮어쓰고 지웁니다]
- 이 배포판으로 누구나 서버를 열 수 있습니다. 다른 사람이 연 서버의 규칙·금품 요구·기록은 그 서버 운영자의 책임입니다 [온라인 기능으로 다른 서버에 옮겨질 수 있습니다]
- 공식 배포처는 이 GitHub 저장소의 릴리스뿐입니다. 다른 곳에서 받은 파일은 바뀌었을 수 있으며, 고친 서버는 랭크에서 빠집니다
- 통계 사이트·온라인 기능·전적·랭킹은 예고 없이 바뀌거나 초기화·중단될 수 있습니다

## 데이터 수집

- 경기·모험 기록(닉네임·UUID, 고른 캐릭터·아이템·증강, 피해·처치 같은 전투 기록, 서버 이름)을 운영자의 통계 서버로 보냅니다. 통계 사이트에 전적·랭킹으로 공개됩니다
- 개인 설정(닉네임·UUID·게임 설정)을 운영자의 서버에 저장해 다른 서버에서도 이어 씁니다
- 버그 신고(/g bug)를 보내면 쓴 글과 닉네임·UUID·위치·캐릭터·라운드·맵이 운영자에게 갑니다. 공개되지 않습니다
- 온라인 기능은 서버 이름(정하지 않으면 서버 MOTD)과 접속 정보를 운영자 서버의 온라인 목록에 올립니다. 방을 열거나 대기 채팅에 들어가면 방 설명·대기 채팅·참가자 닉네임이 다른 서버에도 보입니다
- 채팅 번역은 기본으로 꺼져 있는 선택 기능입니다. 서버 운영자가 AI 서비스 키를 직접 넣어야 켜지며, 켠 서버에서는 채팅 글이 번역을 위해 그 AI 서비스로 보내지고 그 서버에 채팅 기록이 남습니다
- 게임은 플레이어의 IP 주소·비밀번호·결제 정보를 보내지 않습니다
- 서버 운영자는 끌 수 있습니다: 기록 보내기는 `plugins/Gamerule/data/game/global.yml` 의 `fvt_enabled: false` [통계 기록·개인 설정·버그 신고·빌드 추천·랭크 표시가 함께 꺼짐], 온라인 기능은 같은 폴더 `server_mode.yml` 의 `online: false`

## Disclaimer

- This is an unofficial fan-made game
- It is not affiliated with the official creators or rights holders of the original works, such as the Fate series (TYPE-MOON) and Touhou Project (Team Shanghai Alice)
- All rights to the characters, names, settings, artwork and music belong to their respective creators and rights holders
- The other plugins included (Paper, BetterModel, FastAsyncWorldEdit, SkinsRestorer, etc.) belong to their respective authors
- NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
- This game is free and non-commercial
- The operator never asks for money or items and does not accept donations
- Anyone who claims to be the operator and asks for money or account details is an impersonator. Do not respond
- Provided as is. We are not responsible for any problems with files, worlds or PCs caused by installing, updating or running it [updates overwrite and delete files]
- Anyone can open a server with this package. The rules, requests for money and records of servers opened by others are the responsibility of their operators [the online feature can move you to another server]
- The only official source is the releases of this GitHub repository. Files from anywhere else may have been altered, and modified servers are excluded from ranked play
- The stats site, the online feature, match history and rankings may change, be reset or stop without notice

## Data collection

- Match and Adventure records (nickname, UUID, chosen characters, items and augments, combat records such as damage and kills, server name) are sent to the operator's stats server and published on the stats site as match history and rankings
- Personal settings (nickname, UUID, game settings) are stored on the operator's server so they carry over to other servers
- When you send a bug report (/g bug), your text along with your nickname, UUID, position, character, round and map goes to the operator. It is not made public
- The online feature puts the server name (the server MOTD if no name is set) and connection details on the operator's online list. When you open a room or join the lobby chat, the room description, lobby chat and participants' nicknames are also shown to other servers
- Chat translation is an optional feature that is off by default. It turns on only when a server operator enters their own AI service key. On such servers, chat messages are sent to that AI service for translation and a chat log is kept on that server
- The game does not send players' IP addresses, passwords or payment information
- Server operators can turn these off: sending records with `fvt_enabled: false` in `plugins/Gamerule/data/game/global.yml` [this also turns off stats records, personal settings, bug reports, build recommendations and rank display], and the online feature with `online: false` in `server_mode.yml` in the same folder

## 免責事項

- 本作はファンが制作した非公式のファンゲームです
- Fateシリーズ(TYPE-MOON)・東方Project(上海アリス幻樂団)など原作の公式制作会社・権利者とは関係ありません
- キャラクター・名前・設定・イラスト・音楽などの権利は各原作者および権利者に帰属します
- 同梱している他のプラグイン(Paper・BetterModel・FastAsyncWorldEdit・SkinsRestorerなど)の権利は各制作者に帰属します
- Minecraftの公式製品ではなく、Mojang・Microsoftとは関係ありません
- 無料で配布している非営利のゲームです
- 運営者が金銭やアイテムなどを要求することはなく、寄付・支援も受け付けていません
- 運営者を名乗って金銭やアカウント情報を求める人はなりすましです。応じないでください
- 現状のまま提供します。インストール・アップデート・実行中に起きた問題(ファイル・ワールド・PC)について責任を負いません [アップデートはファイルを上書き・削除します]
- この配布物で誰でもサーバーを開けます。他の人が開いたサーバーのルール・金銭の要求・記録は、そのサーバーの運営者の責任です [オンライン機能で他のサーバーへ移動することがあります]
- 公式の配布元はこのGitHubリポジトリのリリースのみです。他の場所で入手したファイルは改変されている可能性があり、改変したサーバーはランクの対象外になります
- 統計サイト・オンライン機能・戦績・ランキングは予告なく変更・初期化・終了することがあります

## データの収集

- 試合・冒険の記録(ニックネーム・UUID、選んだキャラクター・アイテム・オーグメント、ダメージ・キルなどの戦闘記録、サーバー名)を運営者の統計サーバーへ送ります。統計サイトで戦績・ランキングとして公開されます
- 個人設定(ニックネーム・UUID・ゲーム設定)を運営者のサーバーに保存し、他のサーバーでも引き継ぎます
- バグ報告(/g bug)を送ると、書いた内容とニックネーム・UUID・位置・キャラクター・ラウンド・マップが運営者に届きます。公開はされません
- オンライン機能は、サーバー名(未設定ならサーバーのMOTD)と接続情報を運営者サーバーのオンライン一覧に載せます。ルームを開いたり待機チャットに参加したりすると、ルームの説明・待機チャット・参加者のニックネームが他のサーバーにも表示されます
- チャット翻訳は初期状態ではオフの任意機能です。サーバー運営者が自分でAIサービスのキーを入力した場合のみ有効になり、有効なサーバーではチャットが翻訳のためそのAIサービスへ送られ、そのサーバーにチャットログが残ります
- ゲームはプレイヤーのIPアドレス・パスワード・決済情報を送信しません
- サーバー運営者はオフにできます: 記録の送信は `plugins/Gamerule/data/game/global.yml` の `fvt_enabled: false` [統計記録・個人設定・バグ報告・ビルドのおすすめ・ランク表示もまとめてオフ]、オンライン機能は同じフォルダの `server_mode.yml` の `online: false`

## 免责声明

- 本游戏是粉丝制作的非官方同人游戏
- 与 Fate 系列(TYPE-MOON)、东方Project(上海爱丽丝幻乐团)等原作的官方制作方及版权方无关
- 角色、名称、设定、图像、音乐等的权利归各原作者及版权方所有
- 随附的其他插件(Paper、BetterModel、FastAsyncWorldEdit、SkinsRestorer 等)的权利归各自作者所有
- 本游戏不是 Minecraft 官方产品，与 Mojang、Microsoft 无关
- 本游戏免费发布，不以营利为目的
- 运营者不会索要金钱或物品，也不接受任何捐赠或赞助
- 自称运营者并索要金钱或账号信息的人均为冒充者，请勿理会
- 按现状提供。对安装、更新、运行过程中出现的问题(文件、世界存档、电脑)不承担责任 [更新会覆盖并删除文件]
- 任何人都可以用本发布包开设服务器。他人开设的服务器的规则、索要金钱的行为和记录由该服务器的运营者负责 [在线功能可能会把你转移到其他服务器]
- 官方发布渠道仅限本 GitHub 仓库的 Releases。从其他地方获取的文件可能已被篡改，修改过的服务器不参与排位
- 统计网站、在线功能、战绩和排名可能会在不另行通知的情况下变更、重置或停止

## 数据收集

- 对局和冒险记录(昵称、UUID、所选角色、物品和海克斯强化、伤害和击杀等战斗记录、服务器名称)会发送到运营者的统计服务器，并在统计网站上以战绩和排名的形式公开
- 个人设置(昵称、UUID、游戏设置)保存在运营者的服务器上，以便在其他服务器上继续使用
- 发送错误报告(/g bug)时，所写内容以及昵称、UUID、位置、角色、回合和地图会发送给运营者，不会公开
- 在线功能会把服务器名称(未设置时为服务器 MOTD)和连接信息登记到运营者服务器的在线列表。开设房间或加入等待聊天时，房间说明、等待聊天内容和参与者昵称也会显示给其他服务器
- 聊天翻译是默认关闭的可选功能，只有服务器运营者自行输入 AI 服务密钥时才会开启。开启的服务器会把聊天内容发送给该 AI 服务进行翻译，并在该服务器上保留聊天记录
- 游戏不会发送玩家的 IP 地址、密码或支付信息
- 服务器运营者可以关闭：记录发送为 `plugins/Gamerule/data/game/global.yml` 中的 `fvt_enabled: false` [统计记录、个人设置、错误报告、出装推荐和段位显示会一起关闭]，在线功能为同一文件夹中 `server_mode.yml` 的 `online: false`
