### FunControl SetUp :

first of all create an instance of FunControl for example :

```java
FunControl funControl;
```

then initialize this object with its Builder class for example :

```java
funControl = new FunControl.Builder()
                .setFunnyLayout(Funny)
                .setFunnyButton(FunnyButton)
                .setContainer(ViewGroup)
                .setAnimationDuration(long) // Optional 
                .setGravityToExpand(Gravity) // Optional 
                .setWidthToExpand(ViewGroup.LayoutParams.MATCH_PARENT || ViewGroup.LayoutParams.WRAP_CONTENT || int) // Optional 
                .build();
```
### Available methods :

<ul>

<li><b>.expand()</b></li>
<li><b>.collapse()</b></li>
<li><b>.isExpanded()</b></li>

</ul>
