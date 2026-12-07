---
layout: single
title: Veditor Uploader 개인정보처리방침
permalink: /veditor-uploader/privacy/
author_profile: false
canonical_url: https://kangssu.com/veditor-uploader/privacy/
---

Veditor Uploader는 [YouTube API Services](https://developers.google.com/youtube)를 사용합니다. Google의 데이터 처리에 대해서는 [Google 개인정보처리방침](https://policies.google.com/privacy)을 참고하세요.

## 접근하는 정보와 사용 목적

- 승인받은 YouTube 계정의 채널 이름과 ID를 조회해 지정된 채널이 맞는지 확인합니다.
- 업로드 요청에 포함된 MP4, 제목, 설명, 공개 설정, 예약 시각, 콘텐츠 관련 설정을 영상을 게시하는 데 사용합니다.
- 업로드 결과에서 영상 ID와 공개 설정, 예약 시각을 읽어 운영자에게 결과를 보고하고 중복 업로드 방지에 사용합니다.

## 전송과 보관

업로더는 승인 및 영상 업로드에 필요한 정보를 Google의 OAuth 서버와 YouTube API에 HTTPS로 전송합니다. 영상이나 인증 정보를 별도의 중계 서비스에 전송하거나 광고에 사용하지 않습니다. 업로더는 Google 비밀번호를 입력받거나 보관하지 않습니다.

갱신 토큰과 OAuth 클라이언트 설정은 운영자 Windows 계정으로 암호화해 해당 PC에 저장합니다. 액세스 토큰은 API 요청에 사용합니다. 업로드 기록에는 파일의 SHA-256 해시, 영상 ID, 공개 상태, 예약 시각 또는 처리 상태를 보관합니다. 로컬 기록은 인증 유지와 중복 확인에 사용하며 운영자가 삭제할 수 있습니다.

## 연결 해제와 삭제

[Google 계정의 연결된 앱 관리](https://myaccount.google.com/connections)에서 앱의 권한을 철회할 수 있습니다. 해당 PC의 `%LOCALAPPDATA%\veditor\youtube`에서 로컬 인증정보와 업로드 기록을 삭제할 수 있습니다. 이미 YouTube에 올라간 영상 및 예약은 운영자가 YouTube에서 관리합니다.

개인정보 처리 및 삭제에 관한 문의는 [운영자 연락처](/about/)로 보내 주세요. [도구 소개](/veditor-uploader/)와 [이용약관](/veditor-uploader/terms/)도 확인할 수 있습니다.
