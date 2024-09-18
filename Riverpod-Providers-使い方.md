# Riverpod Providers Overview

Riverpodは様々なタイプのプロバイダーを提供しており、それぞれ異なるユースケースに適しています。以下に各プロバイダーの概要と使用例を示します。

## 1. Provider

単純な値を提供します。

### 適している場合
- 設定値や定数を提供する場合
- 他のプロバイダーに基づいて計算された値を提供する場合
- サービスやリポジトリのインスタンスを提供する場合

### 例

```dart
final apiUrlProvider = Provider<String>((ref) => 'https://api.example.com');

final userRepositoryProvider = Provider<UserRepository>((ref) {
  final apiUrl = ref.watch(apiUrlProvider);
  return UserRepository(apiUrl);
});
```

## 2. StreamProvider

ストリームを提供します。

### 適している場合
- リアルタイムデータを扱う場合（例：チャットメッセージ、株価更新）
- バックグラウンドで進行する長時間の処理を監視する場合
- データベースの変更を監視する場合

### 例

```dart
final chatMessagesProvider = StreamProvider<List<Message>>((ref) {
  return FirebaseFirestore.instance
      .collection('messages')
      .orderBy('timestamp')
      .snapshots()
      .map((snapshot) => snapshot.docs.map((doc) => Message.fromFirestore(doc)).toList());
});
```

## 3. FutureProvider

非同期で解決される値を提供します。

### 適している場合
- API呼び出しの結果を提供する
- データベースからの一度きりの読み込み
- 重い計算処理の結果を提供する

### 例

```dart
final userProfileProvider = FutureProvider.family<UserProfile, String>((ref, userId) async {
  final repository = ref.watch(userRepositoryProvider);
  return await repository.fetchUserProfile(userId);
});
```

## 4. StateProvider

外部から変更可能な単純な状態を提供します。

### 適している場合
- フォームの入力値の管理
- トグルスイッチの状態管理
- フィルターやソート順序の管理
- 簡単なカウンターやフラグの管理

### 例

```dart
final counterProvider = StateProvider<int>((ref) => 0);

// 使用例
ElevatedButton(
  onPressed: () => ref.read(counterProvider.notifier).state++,
  child: Text('Increment'),
)
```

## 5. StateNotifierProvider

StateNotifierを使用して複雑な状態を管理します。

### 適している場合
- ユーザーの買い物カートの管理
- TODOリストの管理
- アプリの認証状態の管理
- フォームの複雑な状態管理

### 注意点
- stateは1つのみ保持可能

### 例

```dart
class TodosNotifier extends StateNotifier<List<Todo>> {
  TodosNotifier() : super([]);

  void addTodo(Todo todo) {
    state = [...state, todo];
  }

  void removeTodo(String id) {
    state = state.where((todo) => todo.id != id).toList();
  }
}

final todosProvider = StateNotifierProvider<TodosNotifier, List<Todo>>((ref) {
  return TodosNotifier();
});
```

## 6. ChangeNotifierProvider

ChangeNotifierを使用して状態を管理します（Flutter特有）。

### 注意点
- 複雑な状態管理や大規模なアプリケーションでは、StateNotifierProviderの方が適している場合が多い

### 例

```dart
class Counter extends ChangeNotifier {
  int _count = 0;
  int get count => _count;

  void increment() {
    _count++;
    notifyListeners();
  }
}

final counterProvider = ChangeNotifierProvider((ref) => Counter());
```

## read と watch の違い

### ref.watch()
- プロバイダーの値を監視し、値が変更されるたびにウィジェットを再構築します。
- 通常、buildメソッド内で使用します。

例:
```dart
final count = ref.watch(counterProvider);
```

### ref.read()
- プロバイダーの現在の値を一度だけ読み取ります。
- 値の変更を監視しません。
- 通常、イベントハンドラ（onPressedなど）内で使用します。

例:
```dart
ref.read(counterProvider.notifier).state++;
```

## ベストプラクティス

1. プロバイダーは可能な限り小さく保つ
2. 複雑なロジックはリポジトリやサービスクラスに移動させる
3. 依存関係の注入にはプロバイダーを活用する
4. 状態の更新は明示的に行い、副作用を最小限に抑える