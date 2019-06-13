
#### AutoHeightImage
这是一个可以宽度自定义，高度自适应的图片控件
##### 使用方法
1. xml文件中使用

           <com.gushenge.atools.AutoHeightImage
                android:layout_width="fill_parent"
                android:layout_height="wrap_content"/>

2. anko使用
     ```
     inline fun ViewManager.autoHeightImage(init: AutoHeightImage.() -> Unit): AutoHeightImage {
           return ankoView({ AutoHeightImage(it) }, theme = 0, init = init)
     }
     ```
     ```
     autoHeightImage {
           setImageResource(R.drawable.autoheightimage)
     }
     ```
[<-go back](https://github.com/Gushenge/Atools/wiki)