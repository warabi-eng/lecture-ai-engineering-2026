# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：STEP1→合格、STEP2→不合格、STEP3→合格
- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：runを比較したところ、ParameterにおいてSTEP1とSTEP2の違いはinstruction_shaのみ（git_dirtyは除く）で、MetricsにおいてSTEP1のrunはcitation_rateとexpected_lecture_rateが1だったがSTEP2ではいずれも0となった。また、STEP2のrunのトレースでsearch_materialsを見たところ、検索の結果に講義の回及びページ番号が含まれており、資料の検索は適切に行われていたことが確認できた。そのため、STEP2で不合格となったのはINSTRUCTIONSで回答に出典を含める旨の指示が削除されたことが原因であることがわかった。
- 気づき・疑問：MLflowにおいて、未コミットの変更があった場合にはgit_dirtyに1が表示された。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
