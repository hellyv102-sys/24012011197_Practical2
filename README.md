# Practical-2: Activity Life Cycle and Basic UI

## Aim
Create an Android Application to demonstrate the functions of the Activity Life Cycle and Basic UI.

The application should display **"Hello World"** in a **TextView** at the center of the screen with a **yellow background**. The TextView should have:
- Holo Blue Bright text color
- Font size: 27sp
- Bold and Italic text style

The Activity Life Cycle methods should be demonstrated using:
- Log Messages (Logcat)
- Toast Messages
- Snackbar Messages

---

# Theory

## 1. TextView
TextView is a UI component used to display text on the screen.

### Common Properties of TextView

| Property | Description |
|-----------|------------|
| android:text | Sets text content |
| android:textSize | Sets text size |
| android:textColor | Sets text color |
| android:textStyle | Sets text style (bold, italic) |
| android:id | Unique identifier of view |
| android:layout_width | Width of view |
| android:layout_height | Height of view |

Example:

```xml
<TextView
    android:id="@+id/txtHello"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Hello World"
    android:textSize="27sp"
    android:textColor="@android:color/holo_blue_bright"
    android:textStyle="bold|italic"/>
```

---

## 2. Toast Message

A Toast is a small popup message displayed for a short duration.

### Syntax

```kotlin
Toast.makeText(this,
    "Message",
    Toast.LENGTH_SHORT).show()
```

### Example

```kotlin
Toast.makeText(this,
    "onCreate Called",
    Toast.LENGTH_SHORT).show()
```

---

## 3. Snackbar Message

Snackbar displays a message at the bottom of the screen.

### Syntax

```kotlin
Snackbar.make(view,
    "Message",
    Snackbar.LENGTH_SHORT).show()
```

### Example

```kotlin
Snackbar.make(findViewById(android.R.id.content),
    "onStart Called",
    Snackbar.LENGTH_SHORT).show()
```

---

## 4. Log Message

Log messages are used for debugging and are visible in Logcat.

### Syntax

```kotlin
Log.d("TAG","Message")
```

### Example

```kotlin
Log.d("LifeCycle","onResume Called")
```

---

## 5. ConstraintLayout

ConstraintLayout is a flexible layout used to position UI elements relative to parent or other views.

### Advantages
- Flat view hierarchy
- Better performance
- Easy alignment of views
- Responsive UI design

### Important Constraints

| Constraint | Purpose |
|------------|---------|
| TopToTopOf | Align top |
| BottomToBottomOf | Align bottom |
| StartToStartOf | Align left/start |
| EndToEndOf | Align right/end |

---

# Activity Life Cycle

Activity Life Cycle defines different states through which an Activity passes during its execution.

## Methods

### 1. onCreate()
Called when activity is created.

### 2. onStart()
Called when activity becomes visible.

### 3. onResume()
Called when activity comes to foreground and user can interact.

### 4. onPause()
Called when activity partially loses focus.

### 5. onStop()
Called when activity becomes invisible.

### 6. onRestart()
Called when activity restarts after being stopped.

### 7. onDestroy()
Called before activity is destroyed.

---

## Activity Life Cycle Diagram

```text
onCreate()
     |
     V
onStart()
     |
     V
onResume()
     |
     |
     | User Uses App
     |
     V
onPause()
     |
     V
onStop()
     |
     |
     +-----> onRestart()
     |            |
     |            V
     |        onStart()
     |            |
     |            V
     |        onResume()
     |
     V
onDestroy()
```

---

# XML Code (activity_main.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="#FFFF00">

    <TextView
        android:id="@+id/txtHello"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World"
        android:textColor="@android:color/holo_blue_bright"
        android:textSize="27sp"
        android:textStyle="bold|italic"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent"/>

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

# Kotlin Code (MainActivity.kt)

```kotlin
package com.example.practical2

import android.os.Bundle
import android.util.Log
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import com.google.android.material.snackbar.Snackbar

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        Log.d("LifeCycle", "onCreate Called")
        Toast.makeText(this, "onCreate", Toast.LENGTH_SHORT).show()

        Snackbar.make(
            findViewById(android.R.id.content),
            "onCreate",
            Snackbar.LENGTH_SHORT
        ).show()
    }

    override fun onStart() {
        super.onStart()
        Log.d("LifeCycle", "onStart Called")
    }

    override fun onResume() {
        super.onResume()
        Log.d("LifeCycle", "onResume Called")
    }

    override fun onPause() {
        super.onPause()
        Log.d("LifeCycle", "onPause Called")
    }

    override fun onStop() {
        super.onStop()
        Log.d("LifeCycle", "onStop Called")
    }

    override fun onRestart() {
        super.onRestart()
        Log.d("LifeCycle", "onRestart Called")
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d("LifeCycle", "onDestroy Called")
    }
}
```

---

# Output

1. Yellow background screen appears.
2. "Hello World" displayed at center.
3. Text color is Holo Blue Bright.
4. Text size is 27sp.
5. Text style is Bold and Italic.
6. Toast message appears.
7. Snackbar message appears.
8. All Activity Life Cycle methods are displayed in Logcat.

---

# Result

Thus, an Android Application was successfully created to demonstrate the **Activity Life Cycle**, **TextView**, **Toast Message**, **Snackbar Message**, **Log Messages**, and **ConstraintLayout**.
