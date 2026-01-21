# Agent OS
音声とハンドジェスチャーでコンピューターを操作する、リビング向けの次世代OSコンセプトです。  
Apple Vision Proに近い空間コンピューティングの体験を目指しつつ、頭部装着デバイスではなく「テレビの前に座って使う」ことを前提に設計しています。

<div align="center">
  <a href="https://www.youtube.com/watch?v=wpcc_yXNUjM">
    <img src="./video_thumb.jpg" width="720" alt="Agent OS demo video thumbnail" />
  </a>
  <p><strong>Demo Video</strong> · YouTubeでデモ動画を確認できます</p>
</div>

<div align="center">
  <img src="./image.jpg" width="900" alt="Agent OS concept UI screenshot" />
  <p><strong>Screenshot</strong> · UIの雰囲気</p>
</div>

## 概要
- 直感的な操作（音声＋ジェスチャー）で、日常の情報操作を手放しで行う
- ハード装着なしでリビングに溶け込む体験を重視
- 機能は拡張前提で、追加していくほど可能性が広がるアーキテクチャ

## 現在できること
- YouTubeの検索
- 登録チャンネルの表示
- AIによるWeb検索
- メモ帳へのメモ追加

## 技術スタック
- Frontend: React 19 / Vite
- 3D/Spatial: Three.js
- Utilities: dayjs / diff2html / sonner
- Server: Node.js
