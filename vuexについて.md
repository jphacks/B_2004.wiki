# vuexの簡単な説明
veuxはvue.jsのための状態管理パターン + ライブラリです。アプリケーション内のすべてのコンポーネントのための集中型のstoreとして機能する。vuexアプリケーションの中心にあるものはstoreである。storeは、基本的にアプリケーションの状態(state)を保持するコンテナである。(公式から)

# storeのindex.jsの設定
store内にindex.jsを作成し、state、mutation、action、gettersの設定を行う。
それぞれには関係性があり、stateはローカルで(グローバルに)持ちたい情報を保持する。mutationはstateの変更処理を行うことができ、actionsではmutationno変更ができる。gettersではstateに保持されたデータの取得を行うことができる。(stateでは変更はできない)

