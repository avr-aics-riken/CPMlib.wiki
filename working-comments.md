2015-07-25
----------
- Version1に1系を保存
- Version2のLMR系はmaster

2013-06-29
----------
- 6/28にr11をコミット（usr_TPdomainの実験的な実装）> tag:CPMlib-1.1.0
- r11のコミットを取り消し git rebase -i HEAD~2
- r11 update to 1.0.12  READMEなどの修正
- CPMlib-1.1.0のタグが残ったまま
- r11 からexperimental branchを作成
- r12をexp. brahchで実験的な実装をテスト >> tag:CPMlib-1.0.13

> *Introduce a function to decide the number of division size of a computational domain. This method is pure virtual function.

> *virtual int DecideGregion();

> *@todo Implementation of example. The division method is taken from FFVC.