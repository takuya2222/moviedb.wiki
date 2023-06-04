handleChangeとhandleSubmitの働きをそれぞれ簡単にわかりやすく説明して

ChatGPT
handleChange関数は、入力フィールドの値が変更されるたびに呼び出されます。この関数はChangeイベントを受け取り、入力フィールドの値を更新するために使われます。具体的には、Changeイベントのターゲット（input要素）から値を取得し、useStateフックを使用してqueryという状態変数を更新します。つまり、ユーザーが入力フィールドにテキストを入力するたびに、その値がquery変数に反映されます。

handleSubmit関数は、フォームが送信されたときに呼び出されます。この関数はFormEventを受け取り、デフォルトのフォームの送信動作をキャンセルします（e.preventDefault()）。そして、onSearch関数を呼び出し、現在のqueryの値を引数として渡します。つまり、ユーザーが検索ボタンをクリックすると、現在のqueryの値がonSearch関数に渡され、何らかの検索処理が行われることが期待されます。

inputに何か入力される
→その都度（onChangeはそういうもの）、queryが更新される（onChange={handleChange}で、handleChangeの中にsetQuery(e.target.value);がある為）
→Searchボタンが押される
→handleSubmitの中のonSearch(query);が働く
→MovieSearch.tsxより<SearchBar onSearch={handleSearch} />
→inputに打ち込まれたものが
  const handleSearch = async (query: string) => {
    const results = await searchMovies(query);
    setMovies(results);
  };
　で引数に渡される
→movie.service.tsにqueryが渡され、APIを叩きヒットした映画をpick upする！！！


つまり、handleChange関数は入力フィールドの値を更新し、handleSubmit関数はフォームの送信時に検索処理を実行するために使用されます。これにより、ユーザーが検索ボタンをクリックするか、Enterキーを押すと、現在の検索クエリがonSearch関数に渡されます。