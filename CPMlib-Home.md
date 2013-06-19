## Cartesian Partitioning Management library

## COPYRIGHT
Copyright (C) 2012-2013 Institute of Industrial Science, The University of Tokyo.
All rights reserved.

## LICENSE
BSD (2-clause) License 

## CONTRIBUTORS
Kenji    Ono

Yasuhiro Kawashima

## RELEASE

### Version 1.0.9                 02 May  2013
(1) LISENCEファイルの追加
(2) マニュアルの修正


### Version 1.0.8                 03 Apr. 2013
(1)ActiveSubdomainファイル対応を追加
  ・cpm_ParaManager::VoxelInit_Subdomain関数追加
  ・cpm_GlobalDomainInfo::ReadActiveSubdomainFile関数追加
  ・cpm_GlobalDomainInfo::isMatchEndianSbdmMagick関数追加
  ・cpm_ParaManager::IsOuterBoundary関数追加
  ・cpm_ParaManager::IsInnerBoundary関数追加
  ・エラーコードを追加
    cpm_Define.h
    CPM_ERROR_OPEN_SBDM             =3012
    CPM_ERROR_READ_SBDM_HEADER      =3013
    CPM_ERROR_READ_SBDM_FORMAT      =3014
    CPM_ERROR_READ_SBDM_DIV         =3015
    CPM_ERROR_READ_SBDM_CONTENTS    =3016
    CPM_ERROR_SBDM_NUMDOMAIN_ZERO   =3017
    CPM_ERROR_MISMATCH_DIV_SUBDOMAIN=3018
  ・エンディアンユーティリティヘッダーを追加
    cpm_EndianUtil.h
  ・ファイルパスユーティリティヘッダーを追加
    cpm_PathUtil.h


### Version 1.0.6                 25 Aug. 2012
(1)REAL_TYPEの廃止
(2)TextParserのシングルトンから通常のインスタンスへの変更に伴う修正


### Version 1.0.5                  4 Aug. 2012
自動分割数の決定アルゴリズムについて，冗長な処理を修正．


Version 1.0.4                  9 July 2012
buildid 20120709_0900
(1)cpm-unameシェルスクリプトの修正

(2)configure時のFortran90コンパイラコマンド指定に関する追記（マニュアル）
	FC，FCFLAGS環境変数を使用する旨を記述．


### Version 1.0.3                  3 July 2012

(1)GetHostNameメソッドの追加

(2)GetBndIndexExtGcメソッドの追加

(3)インデクスと原点座標に関する図追加（マニュアル）

(4)CPM Op，CPM Datatype 列挙型に関する補足を追記（マニュアル）


### Version 1.0.2                 27 June 2012
- Add the explanation of asynchronous communication for user's guide

- Correction of domain decomposition information in a fie format

- Change the specification of cpm_ParaManager::VoxelInit

### Version 1.0.1                 25 June 2012
- Change order of X_MINUS,...,Z_PLUS

### Version 1.0.0                 18 June 2012
- Initial release