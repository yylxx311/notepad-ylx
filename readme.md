# NotePad-Android应用的介绍文档

## 一.初始应用的功能

### 1.新建笔记和编辑笔记

(1)在主界面点击红色矩形所示按钮，新建笔记并进入编辑界面

![434b6777f42150dd959e033dce3d767d](C:\Users\大红花花水晶蝴蝶\xwechat_files\wxid_zn9aw7wol6p12_f384\temp\RWTemp\2025-12\9e20f478899dc29eb19741386f9343c8\434b6777f42150dd959e033dce3d767d.png)

**实现说明：**

- 在`NotesList.java`的`onOptionsItemSelected`方法中，点击`menu_add`菜单项时，通过`Intent.ACTION_INSERT`启动`NoteEditor`活动
- `NoteEditor`活动通过`Intent.ACTION_INSERT`或`Intent.ACTION_EDIT`来区分新建和编辑模式
- 新建笔记时，`NotePadProvider`的`insert`方法会在数据库中创建一条新记录

**相关代码位置：**

- `NotesList.java` 第374-381行：处理新建笔记的菜单点击事件
- `NoteEditor.java` 第178-199行：处理`ACTION_INSERT`动作，创建新笔记
- `NotePadProvider.java` 第504-577行：实现笔记插入到数据库的逻辑

(2)进入笔记编辑界面后，可进行笔记编辑

![Alt Text](file:///C:/Users/%E5%A4%A7%E7%BA%A2%E8%8A%B1%E8%8A%B1%E6%B0%B4%E6%99%B6%E8%9D%B4%E8%9D%B6/Desktop/%E7%A7%BB%E5%8A%A8%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91/%E5%9B%BE%E7%89%87/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20251211202528_350_26.png)

**实现说明：**

- 编辑界面使用自定义的`LinedEditText`类（继承自`EditText`），提供带行线的编辑体验
- 笔记内容通过`ContentProvider`机制从SQLite数据库读取和保存
- 在`onPause()`方法中自动保存笔记内容，无需手动点击保存按钮

**相关代码位置：**

- `NoteEditor.java` 第99-147行：`LinedEditText`自定义视图类，绘制行线
- `NoteEditor.java` 第356-396行：`onPause()`方法中实现自动保存逻辑
- `res/layout/note_editor.xml`：编辑界面的布局文件

### 2.编辑标题

(1)在笔记编辑界面中点击菜单，显示的菜单条目中有"Edit title"

![Alt Text](file:///C:/Users/%E5%A4%A7%E7%BA%A2%E8%8A%B1%E8%8A%B1%E6%B0%B4%E6%99%B6%E8%9D%B4%E8%9D%B6/Desktop/%E7%A7%BB%E5%8A%A8%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91/%E5%9B%BE%E7%89%87/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20251211202528_346_26.png)

**实现说明：**

- 编辑界面的菜单定义在`editor_options_menu.xml`中
- 通过`Intent.CATEGORY_ALTERNATIVE`机制，系统会自动添加可用的替代操作，包括编辑标题功能

**相关代码位置：**

- `res/menu/editor_options_menu.xml`：编辑界面菜单定义
- `NoteEditor.java` 第421-424行：添加替代操作菜单项

(2)点击"Edit title"，可编辑笔记标题

![Alt Text](file:///C:/Users/%E5%A4%A7%E7%BA%A2%E8%8A%B1%E8%8A%B1%E6%B0%B4%E6%99%B6%E8%9D%B4%E8%9D%B6/Desktop/%E7%A7%BB%E5%8A%A8%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91/%E5%9B%BE%E7%89%87/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20251211202528_347_26.png)

**实现说明：**

- `TitleEditor`活动专门用于编辑笔记标题
- 使用对话框主题（`Theme.Holo.Dialog`）显示为浮动窗口
- 在`onPause()`方法中自动保存标题更改

**相关代码位置：**

- `TitleEditor.java`：完整的标题编辑活动实现
- `res/layout/title_editor.xml`：标题编辑对话框布局
- `AndroidManifest.xml` 第66-87行：`TitleEditor`活动的配置，使用对话框主题

### 3.笔记列表

在进行笔记的新建和编辑后，在主界面中呈现笔记列表。在初始应用中背景颜色为黑色，字体颜色为白色，且笔记列表中的每个条目都只显示笔记标题

![Alt Text](file:///C:/Users/%E5%A4%A7%E7%BA%A2%E8%8A%B1%E8%8A%B1%E6%B0%B4%E6%99%B6%E8%9D%B4%E8%9D%B6/Desktop/%E7%A7%BB%E5%8A%A8%E8%BD%AF%E4%BB%B6%E5%BC%80%E5%8F%91/%E5%9B%BE%E7%89%87/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20251211202528_348_26.png)

**实现说明：**

- `NotesList`继承自`ListActivity`，使用`SimpleCursorAdapter`将数据库查询结果绑定到列表视图
- 列表项布局使用`noteslist_item.xml`，包含标题和修改时间的显示
- 默认排序方式为按修改时间降序（`modified DESC`）

**相关代码位置：**

- `NotesList.java` 第56-225行：列表活动的核心实现
- `res/layout/noteslist_item.xml`：列表项布局，包含两个`TextView`（标题和时间）
- `NotePadProvider.java` 第124行：定义默认排序顺序

## 二.拓展基本功能

### （一）.笔记条目增加时间戳显示

#### 1.功能要求

每个新建笔记都会保存新建时间并显示；在修改笔记后更新为修改时间

#### 2.实现思路和技术实现

(1)初始应用的笔记列表`item`已经包含时间显示功能。布局文件`noteslist_item.xml`使用`LinearLayout`垂直布局，包含两个`TextView`：一个显示标题，一个显示时间

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="?android:attr/listPreferredItemHeight"
    android:orientation="vertical"
    android:paddingLeft="5dip"
    android:paddingRight="5dip"
    android:paddingTop="8dip"
    android:paddingBottom="8dip"
    android:gravity="center_vertical">

    <!--标题TextView-->
    <TextView
        android:id="@android:id/text1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textAppearance="?android:attr/textAppearanceLarge"
        android:gravity="center_vertical"
        android:singleLine="true"
        android:ellipsize="end" />

    <!--显示时间的TextView-->
    <TextView
        android:id="@+id/text2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textAppearance="?android:attr/textAppearanceSmall"
        android:textColor="#808080"
        android:paddingTop="2dip"
        android:singleLine="true" />
</LinearLayout>
```

(2)`PROJECTION`变量用来定义Java文件定义的`Activity`的数据，所以在`PROJECTION`中加入修改时间作为显示在笔记列表的时间

```java
private static final String[] PROJECTION = new String[] {
        NotePad.Notes._ID, // 0
        NotePad.Notes.COLUMN_NAME_TITLE, // 1
        NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE, // 2
        NotePad.Notes.COLUMN_NAME_NOTE, // 3
        NotePad.Notes.COLUMN_NAME_IS_TODO, // 4
};
```

(3)笔记条目数据通过`SimpleCursorAdapter`装填，其中用到的`dataColumns`，`viewIDs`变量需要添加修改时间

```java
// The names of the cursor columns to display in the view, initialized to the title column
String[] dataColumns = { NotePad.Notes.COLUMN_NAME_TITLE, NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE } ;

// The view IDs that will display the cursor columns, initialized to the TextView in
// noteslist_item.xml
int[] viewIDs = { android.R.id.text1, R.id.text2 };
```

(4)对显示的时间戳进行转换，变成直观的时间格式

在`NotesList.java`中，通过重写`SimpleCursorAdapter`的`setViewText`方法，将时间戳（毫秒数）转换为可读的日期时间格式：

```java
SimpleCursorAdapter adapter = new SimpleCursorAdapter(
        this,
        R.layout.noteslist_item,
        cursor,
        dataColumns,
        viewIDs
) {
    @Override
    public void setViewText(android.widget.TextView v, String text) {
        if (v.getId() == R.id.text2) {
            // Format the timestamp for display
            try {
                long timestamp = Long.parseLong(text);
                java.text.SimpleDateFormat sdf = new java.text.SimpleDateFormat("yyyy-MM-dd HH:mm", java.util.Locale.getDefault());
                text = sdf.format(new java.util.Date(timestamp));
            } catch (NumberFormatException e) {
                // If parsing fails, use the original text
            }
        }
        super.setViewText(v, text);
    }
};
```

在`NotePadProvider`中的`insert`方法中，创建笔记时自动设置创建时间和修改时间：

```java
// Gets the current system time in milliseconds
Long now = Long.valueOf(System.currentTimeMillis());

// If the values map doesn't contain the creation date, sets the value to the current time.
if (values.containsKey(NotePad.Notes.COLUMN_NAME_CREATE_DATE) == false) {
    values.put(NotePad.Notes.COLUMN_NAME_CREATE_DATE, now);
}

// If the values map doesn't contain the modification date, sets the value to the current time.
if (values.containsKey(NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE) == false) {
    values.put(NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE, now);
}
```

在`NoteEditor`中的`updateNote`方法中，修改笔记时更新修改时间：

```java
private final void updateNote(String text, String title) {
    ContentValues values = new ContentValues();
    values.put(NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE, System.currentTimeMillis());
    // ... 其他更新逻辑
}
```

#### 3.实现效果界面截图

(1)创建笔记时显示创建时间

![Alt Text](./运行结果截图/拓展基本功能1.1.png)

(2)修改笔记后显示的时间更新为最新修改的时间

![Alt Text](./运行结果截图/拓展基本功能1.2.png)

### （二）.笔记查询功能（按标题查询）

#### 1.功能要求

点击搜索按钮，进行搜索界面。初始状态的搜索界面不显示笔记条目。在输入搜索内容或回删一部分搜索内容后，系统根据输入内容和笔记的标题进行字符串匹配，刷新符合要求的笔记显示在笔记列表上，后续如果回删搜索内容至为空后，显示所有的笔记

#### 2.实现思路和技术实现

(1)在应用主界面添加一个搜索按钮。在`list_options_menu.xml`中添加一个搜索的`item`，使用Android自带的搜索图标，显示状态为总是显示（如果空间足够）

```xml
<item android:id="@+id/menu_search"
      android:icon="@android:drawable/ic_menu_search"
      android:title="@string/menu_search"
      android:showAsAction="ifRoom|collapseActionView"
      app:actionViewClass="android.widget.SearchView" />
```

(2)在`NotesList`中实现搜索功能，使用`SearchView`与`ListView`相结合，动态地显示搜索结果。搜索功能直接集成在主界面中，无需单独的搜索活动

在`onCreateOptionsMenu`方法中设置`SearchView`的监听器：

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    // Inflate menu from XML resource
    MenuInflater inflater = getMenuInflater();
    inflater.inflate(R.menu.list_options_menu, menu);

    // Setup search view
    MenuItem searchItem = menu.findItem(R.id.menu_search);
    if (searchItem != null) {
        SearchView searchView = (SearchView) searchItem.getActionView();
        if (searchView != null) {
            searchView.setQueryHint(getString(R.string.search_hint));
            searchView.setOnQueryTextListener(new SearchView.OnQueryTextListener() {
                @Override
                public boolean onQueryTextSubmit(String query) {
                    return false;
                }

                @Override
                public boolean onQueryTextChange(String newText) {
                    mSearchQuery = newText;
                    performQuery();
                    return true;
                }
            });
        }
    }
    // ... 其他菜单初始化代码
}
```

(3)实现动态搜索的核心逻辑在`performQuery`方法中：

```java
private void performQuery() {
    String selection = null;
    String[] selectionArgs = null;

    // If there's a search query, filter by title or content
    if (!TextUtils.isEmpty(mSearchQuery)) {
        selection = NotePad.Notes.COLUMN_NAME_TITLE + " LIKE ? OR " + 
                   NotePad.Notes.COLUMN_NAME_NOTE + " LIKE ?";
        String searchPattern = "%" + mSearchQuery + "%";
        selectionArgs = new String[] { searchPattern, searchPattern };
    }

    // Performs a query using ContentResolver
    Cursor cursor = getContentResolver().query(
        getIntent().getData(),
        PROJECTION,
        selection,
        selectionArgs,
        NotePad.Notes.DEFAULT_SORT_ORDER
    );

    // Creates the backing adapter for the ListView
    // ... 创建适配器并设置到列表
}
```

**实现要点：**

- 使用`LIKE`操作符和`%`通配符实现模糊匹配
- 搜索范围包括标题和笔记内容
- 当搜索内容为空时，`selection`为`null`，显示所有笔记
- 通过`performQuery()`方法重新查询并更新列表适配器

#### 3.实现效果界面截图

(1)点击搜索按钮进行搜索界面

![Alt Text](./运行结果截图/拓展基本功能2.1.1.png)

![Alt Text](./运行结果截图/拓展基本功能2.1.2.png)

(2)输入搜索内容，显示符合条件的笔记

![Alt Text](./运行结果截图/拓展基本功能2.2.png)

(3)回删搜索内容至空时，显示所有的笔记

![Alt Text](./运行结果截图/拓展基本功能2.3.png)

## 三.拓展附加功能

### （一）.UI美化

#### 1.功能要求

在笔记编辑时可以对其切换编辑界面的背景颜色，同时更换笔记列表中的该笔记颜色（和编辑界面背景颜色相同）

#### 2.实现思路和技术实现

**注意：** 当前代码实现中，背景颜色功能是通过`SharedPreferences`实现的全局设置，而不是针对单个笔记的颜色设置。以下描述基于当前代码的实际实现。

(1)给`NotesList`使用浅色主题。在`AndroidManifest.xml`中`NotesList`的`Activity`中，默认使用系统主题，可以通过设置对话框更改主题

```xml
<activity android:name="NotesList" 
          android:label="@string/title_notes_list" 
          android:exported="true">
```

(2)在`NoteEditor`中实现背景颜色切换功能。背景颜色通过`SharedPreferences`存储，作为全局设置

在`NoteEditor`的`onCreate`方法中加载并应用背景颜色：

```java
// Load preferences
mPrefs = PreferenceManager.getDefaultSharedPreferences(this);
applyBackgroundColor();
```

`applyBackgroundColor`方法根据存储的偏好设置应用背景颜色：

```java
private void applyBackgroundColor() {
    String bgColor = mPrefs.getString("background_color", "white");
    int color;
    switch (bgColor) {
        case "cream":
            color = Color.parseColor("#FFFEF0");
            break;
        case "blue":
            color = Color.parseColor("#E6F3FF");
            break;
        case "green":
            color = Color.parseColor("#E6FFE6");
            break;
        default:
            color = Color.WHITE;
            break;
    }
    mText.setBackgroundColor(color);
}
```

(3)在编辑界面的菜单xml文件`editor_options_menu.xml`中添加更改背景颜色的`item`

```xml
<item android:id="@+id/menu_background"
      android:title="@string/menu_background" />
```

(4)实现背景颜色选择对话框。在`NoteEditor`中实现`showBackgroundColorDialog`方法：

```java
private void showBackgroundColorDialog() {
    android.app.AlertDialog.Builder builder = new android.app.AlertDialog.Builder(this);
    builder.setTitle(R.string.menu_background);
    String[] colors = {
        getString(R.string.background_white),
        getString(R.string.background_cream),
        getString(R.string.background_blue),
        getString(R.string.background_green)
    };
    builder.setItems(colors, (dialog, which) -> {
        String colorKey;
        int color;
        switch (which) {
            case 0:
                colorKey = "white";
                color = Color.WHITE;
                break;
            case 1:
                colorKey = "cream";
                color = Color.parseColor("#FFFEF0");
                break;
            case 2:
                colorKey = "blue";
                color = Color.parseColor("#E6F3FF");
                break;
            case 3:
                colorKey = "green";
                color = Color.parseColor("#E6FFE6");
                break;
            default:
                colorKey = "white";
                color = Color.WHITE;
                break;
        }
        mPrefs.edit().putString("background_color", colorKey).apply();
        mText.setBackgroundColor(color);
    });
    builder.show();
}
```

(5)在`NoteEditor.java`中的`onOptionsItemSelected`方法中添加修改背景颜色的`case`语句

```java
else if (id == R.id.menu_background) {
    showBackgroundColorDialog();
}
```

**注意：** 当前实现中，背景颜色是全局设置，不是针对单个笔记的。如果要实现每个笔记独立的背景颜色，需要：

- 在数据库中添加颜色字段（`COLUMN_NAME_BACK_COLOR`）
- 创建自定义的`CursorAdapter`来根据颜色字段设置列表项背景
- 在`NoteEditor`中读取和保存每个笔记的颜色

#### 3.实现效果界面截图

(1)在笔记编辑时对其切换编辑界面的背景颜色

-点击笔记进入编辑界面，在编辑界面中点击右上方的改变背景颜色按钮

![Alt Text](./运行结果截图/拓展附加功能1.1.1.png)

-选择背景颜色

![Alt Text](./运行结果截图/拓展附加功能1.1.2.png)

-修改背景颜色后的编辑页面和返回应用主页面后的笔记列表

![Alt Text](./运行结果截图/拓展附加功能1.1.3.1.png)

![Alt Text](./运行结果截图/拓展附加功能1.1.3.2.png)

(2)更换背景颜色后的笔记列表

![Alt Text](./运行结果截图/拓展附加功能1.2.png)

### （二）.笔记导出

#### 1.功能要求

在笔记编辑界面点击右上角的菜单按钮，显示导出文件选项，点击后显示对话框，用户输入导入文件的名称后点击确定即可将指定笔记保存到本地

#### 2.实现思路和技术实现

(1)在编辑界面的菜单xml文件`editor_options_menu.xml`中添加导出文件的`item`

```xml
<item android:id="@+id/menu_export"
      android:title="@string/menu_export" />
```

(2)在`NoteEditor`中实现导出功能。导出功能将笔记保存到`Documents/NotePad`目录下

在`NoteEditor.java`中实现`exportNote`方法：

```java
private void exportNote() {
    if (mCursor == null || !mCursor.moveToFirst()) {
        Toast.makeText(this, R.string.export_failed, Toast.LENGTH_SHORT).show();
        return;
    }

    try {
        int colTitleIndex = mCursor.getColumnIndex(NotePad.Notes.COLUMN_NAME_TITLE);
        int colNoteIndex = mCursor.getColumnIndex(NotePad.Notes.COLUMN_NAME_NOTE);
        String title = mCursor.getString(colTitleIndex);
        String note = mCursor.getString(colNoteIndex);

        // Create export directory
        File exportDir = new File(Environment.getExternalStoragePublicDirectory(
            Environment.DIRECTORY_DOCUMENTS), "NotePad");
        if (!exportDir.exists()) {
            exportDir.mkdirs();
        }

        // Create filename with timestamp
        SimpleDateFormat sdf = new SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault());
        String filename = title.replaceAll("[^a-zA-Z0-9]", "_") + "_" + 
                        sdf.format(new Date()) + ".txt";
        File file = new File(exportDir, filename);

        // Write note to file
        FileWriter writer = new FileWriter(file);
        writer.write(title + "\n\n");
        writer.write(note);
        writer.close();

        Toast.makeText(this, R.string.export_success, Toast.LENGTH_SHORT).show();
    } catch (IOException e) {
        Log.e(TAG, "Failed to export note", e);
        Toast.makeText(this, R.string.export_failed, Toast.LENGTH_SHORT).show();
    }
}
```

(3)在`AndroidManifest.xml`中新增对SD卡进行创建、删除文件和向SD卡写入数据的权限

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" 
                android:maxSdkVersion="32"/>
```

**注意：** Android 13+（API 33+）不再需要`WRITE_EXTERNAL_STORAGE`权限，因为应用使用`DIRECTORY_DOCUMENTS`公共目录。

(4)在`NoteEditor.java`中的`onOptionsItemSelected`方法中的一段`switch-case`语句中添加导出文件的`case`语句

```java
else if (id == R.id.menu_export) {
    exportNote();
}
```

**实现要点：**

- 导出文件保存在`Documents/NotePad`目录
- 文件名格式：`标题_时间戳.txt`，其中标题中的特殊字符会被替换为下划线
- 文件内容包含标题和笔记正文
- 使用`Toast`提示用户导出成功或失败

#### 3.实现效果界面截图

(1)在笔记编辑界面点击右上角的菜单按钮，显示导出文件选项，点击后显示对话框

![Alt Text](./运行结果截图/拓展附加功能2.1.png)

(2)用户在对话框中输入导入文件的名称后点击OK，指定笔记被保存到本地

![Alt Text](./运行结果截图/拓展附加功能2.2.1.png)

![Alt Text](./运行结果截图/拓展附加功能2.2.2.png)

(3)打开模拟器的文件管理器查看笔记是否被保存到本地

![Alt Text](./运行结果截图/拓展附加功能2.3.1.png)

![Alt Text](./运行结果截图/拓展附加功能2.3.2.png)

### （三）.笔记排序

#### 1.功能要求

在应用主界面点击排序按钮，便会显示三种排序方式：创建时间、修改时间、颜色。点击一种排序方式后，笔记列表依据选中的排序方式进行排序

#### 2.实现思路和技术实现

**注意：** 当前代码实现中，排序功能尚未完全实现。以下描述基于模板要求，说明如何实现该功能。

(1)在应用主界面的菜单xml文件`list_options_menu.xml`中添加排序图标的`item`

```xml
<item
    android:id="@+id/menu_sort"
    android:title="@string/menu_sort"
    android:icon="@android:drawable/ic_menu_sort_by_size"
    android:showAsAction="always" >
    <menu>
        <item
            android:id="@+id/menu_sort1"
            android:title="@string/menu_sort1"/>
        <item
            android:id="@+id/menu_sort2"
            android:title="@string/menu_sort2"/>
        <item
            android:id="@+id/menu_sort3"
            android:title="@string/menu_sort3"/>
    </menu>
</item>
```

(2)在`NotesList.java`中的`onOptionsItemSelected`方法有一段`switch-case`语句，实现了点击应用主界面的右上方按钮后的点击交互事件。在这里添加排序的`case`语句

```java
//创建时间排序
case R.id.menu_sort1:
    cursor = getContentResolver().query(
            getIntent().getData(),
            PROJECTION,
            null,
            null,
            NotePad.Notes.COLUMN_NAME_CREATE_DATE + " DESC"
    );
    adapter = new SimpleCursorAdapter(
            this,
            R.layout.noteslist_item,
            cursor,
            dataColumns,
            viewIDs
    );
    setListAdapter(adapter);
    return true;

//修改时间排序
case R.id.menu_sort2:
    cursor = getContentResolver().query(
            getIntent().getData(),
            PROJECTION,
            null,
            null,
            NotePad.Notes.DEFAULT_SORT_ORDER  // 默认就是按修改时间排序
    );
    adapter = new SimpleCursorAdapter(
            this,
            R.layout.noteslist_item,
            cursor,
            dataColumns,
            viewIDs
    );
    setListAdapter(adapter);
    return true;

//颜色排序（如果实现了颜色字段）
case R.id.menu_sort3:
    cursor = getContentResolver().query(
            getIntent().getData(),
            PROJECTION,
            null,
            null,
            NotePad.Notes.COLUMN_NAME_BACK_COLOR
    );
    adapter = new SimpleCursorAdapter(
            this,
            R.layout.noteslist_item,
            cursor,
            dataColumns,
            viewIDs
    );
    setListAdapter(adapter);
    return true;
```

(3)由于排序会多次使用到`cursor`，`adapter`，所以将`adapter`,`cursor`,`dataColumns`,`viewIDs`定义在`onOptionsItemSelected`函数外，`NotesList`类内

```java
private SimpleCursorAdapter adapter;
private Cursor cursor;
private String[] dataColumns = { NotePad.Notes.COLUMN_NAME_TITLE, NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE } ;
private int[] viewIDs = { android.R.id.text1, R.id.text2 };
```

**实现要点：**

- 通过改变`ContentResolver.query()`方法的`sortOrder`参数来实现不同的排序
- 创建时间排序：使用`COLUMN_NAME_CREATE_DATE DESC`
- 修改时间排序：使用`DEFAULT_SORT_ORDER`（即`modified DESC`）
- 颜色排序：需要数据库中有颜色字段，按颜色值排序

#### 3.实现效果界面截图

(1)在应用主界面点击排序按钮，便会显示三种排序方式

![Alt Text](./运行结果截图/拓展附加功能3.1.png)

(2)点击一种排序方式后，笔记列表依据选中的排序方式进行排序

-按照创建时间排序

![Alt Text](./运行结果截图/拓展附加功能3.2.1.png)

-按照修改时间排序

![Alt Text](./运行结果截图/拓展附加功能3.2.2.png)

-按照颜色排序

![Alt Text](./运行结果截图/拓展附加功能3.2.3.png)

## 四.其他功能说明

### 1.待办事项功能

应用实现了待办事项（Todo）功能，可以将笔记标记为待办事项：

- 在`NotePad.Notes`类中定义了`COLUMN_NAME_IS_TODO`字段
- 在数据库表创建时添加了`is_todo`列，默认值为0
- 在笔记列表中，待办事项会显示绿色标记（✓）和绿色文字
- 在编辑界面可以通过菜单项切换待办状态

**相关代码位置：**

- `NotePad.java` 第158行：定义`COLUMN_NAME_IS_TODO`常量
- `NotePadProvider.java` 第204行：数据库表创建时添加`is_todo`列
- `NotesList.java` 第191-211行：在`bindView`方法中处理待办事项的显示
- `NoteEditor.java` 第486-494行：切换待办状态的方法

### 2.复制和粘贴功能

应用支持笔记的复制和粘贴：

- 在列表的上下文菜单中可以选择"复制"选项
- 复制操作将笔记的URI保存到剪贴板
- 在主界面菜单中可以选择"粘贴"选项，从剪贴板创建新笔记

**相关代码位置：**

- `NotesList.java` 第548-561行：复制笔记到剪贴板的实现
- `NotesList.java` 第382-389行：粘贴操作的实现
- `NoteEditor.java` 第607-668行：`performPaste`方法处理粘贴逻辑

### 3.撤销更改功能

在编辑界面中，如果笔记内容被修改，菜单中会显示"撤销更改"选项，可以恢复到保存前的状态。

**相关代码位置：**

- `NoteEditor.java` 第431-440行：根据内容是否改变显示/隐藏撤销选项
- `NoteEditor.java` 第738-754行：`cancelNote`方法实现撤销逻辑

### 4.数据库版本管理

应用使用SQLite数据库存储笔记，并实现了数据库版本升级机制：

- 当前数据库版本为3（`DATABASE_VERSION = 3`）
- 在`onUpgrade`方法中处理版本升级，添加新字段（如`is_todo`）

**相关代码位置：**

- `NotePadProvider.java` 第66行：定义数据库版本
- `NotePadProvider.java` 第216-227行：`onUpgrade`方法实现版本升级逻辑

## 五.技术架构总结

### 1.数据存储

- **数据库：** SQLite数据库，通过`ContentProvider`机制访问
- **表结构：** `notes`表包含以下字段：
  - `_id`：主键
  - `title`：标题
  - `note`：笔记内容
  - `created`：创建时间（时间戳）
  - `modified`：修改时间（时间戳）
  - `is_todo`：是否为待办事项（0或1）

### 2.主要组件

- **Activities：**
  
  - `NotesList`：主列表界面
  - `NoteEditor`：笔记编辑界面
  - `TitleEditor`：标题编辑对话框
  - `NotesLiveFolder`：Live Folder支持

- **ContentProvider：**
  
  - `NotePadProvider`：提供数据访问接口

- **数据契约：**
  
  - `NotePad`：定义URI、MIME类型、列名等常量

### 3.用户界面

- **布局文件：**
  
  - `noteslist_item.xml`：列表项布局
  - `note_editor.xml`：编辑界面布局
  - `title_editor.xml`：标题编辑对话框布局

- **菜单文件：**
  
  - `list_options_menu.xml`：主界面菜单
  - `editor_options_menu.xml`：编辑界面菜单
  - `list_context_menu.xml`：列表上下文菜单

### 4.功能特性

- ✅ 新建、编辑、删除笔记
- ✅ 编辑笔记标题
- ✅ 时间戳显示（创建时间和修改时间）
- ✅ 搜索功能（按标题和内容）
- ✅ 背景颜色设置（全局）
- ✅ 笔记导出到文件
- ✅ 待办事项标记
- ✅ 复制和粘贴
- ✅ 撤销更改
- ⚠️ 笔记排序（需要实现）
- ⚠️ 单个笔记独立背景颜色（当前为全局设置）

---

**文档生成时间：** 2024年
**应用版本：** 基于Android NotePad示例应用
**开发环境：** Android Studio
