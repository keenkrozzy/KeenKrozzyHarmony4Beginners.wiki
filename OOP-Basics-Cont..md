![bitmoji](https://render.bitstrips.com/v2/cpanel/9945232-291947202_3-s1-v1.png?transparent=1&palette=1&width=246)  
I have returned To continue my teaching. I had like three **real** strangers tell me the OOP Basics really helped them. That's makes me feel happy. They say helping others will make you happier than being rich. However, if you believe that then your pretty gullable. I bought a $400 gold Seiko Kinetic-charging watch for myself last Christmas and that brings me a crap load of happiness when I see people notice it... Now people are kinder towards me too. Humans are strange.

## Let's look at some code.

```csharp
using System;
using UnityEngine;

namespace Verse
{
    public sealed class IngredientCount
    {
        public ThingFilter filter = new ThingFilter();

        private float count = 1f;

        public bool IsFixedIngredient
        {
            get
            {
                return this.filter.AllowedDefCount == 1;
            }
        }

        public IngredientCount()
        {
        }

        public int CountRequiredOfFor(ThingDef thingDef, RecipeDef recipe)
        {
            float single = recipe.IngredientValueGetter.ValuePerUnitOf(thingDef);
            return Mathf.CeilToInt(this.count / single);
        }

        public float GetBaseCount()
        {
            return this.count;
        }

        public void ResolveReferences()
        {
            this.filter.ResolveReferences();
        }

        public void SetBaseCount(float count)
        {
            this.count = count;
        }

        public override string ToString()
        {
            return string.Concat(new object[] { "(", this.count, "x ", this.filter.ToString(), ")" });
        }
    }
}
```
![bitmoji](https://render.bitstrips.com/v2/cpanel/8643950-291947202_3-s1-v1.png?transparent=1&palette=1&width=246)  

Now I need to make something crystal clear for any would-be programmers. Studies show that cussing when used in moderation can drive home a point, so _**listen the fuck up.**_  

Programming isn't like learning how to use Microsoft Word. You can't just study every part of it and declare that you have mastered it until the next update adds something new. If you want to learn how to program, you need to understand that programming _**IS** learning_. It's impossible to retain knowledge about every little piece of functionality in every Class library known to man. This is because when you are programming, you are creating new classes. Therefor, programming is constantly changing and there is **always more to learn**.  

![bitmoji](https://render.bitstrips.com/v2/cpanel/10211624-291947202_3-s1-v1.png?transparent=1&palette=1&width=246)  

## So let's start bustin' this code up and get our learn-good hats  
Yeah that wasn't very funny or witty for a section header. I'll probably edit that later.  
```csharp
using System;
using UnityEngine;

namespace Verse
{
}
```
**Using** and **namespace** are directly related to the OOP terms **Framework**, **Library**, **API**, and **Interface**.  
So what do these mean? Well, it depends on who you are talking to. Different companies and programmers love to have slightly different definitions of this stuff. Let's look at Java and C#  
> **Java** = The **Java Class Library**.  
> The **Java Class Library** is seperated into four _editions_.  
> Each _edition_ supports a collection of **Java APIs**.  
> A **Java API** is made up of _Java Packages_.  
> A _Java Package_ is made up of related **Java Interfaces**.  
> A **Java Interface** is made up of **Classes** that work together to serve a purpose.  

> **.NET Framework** = The **Framework Class Library** and The **Base Class Library**  
> The **Class Libraries** are made up of a hierarchy of **namespaces**.  
> A **namespace** is a collection of **Classes** that work together to serve a purpose.  
> A **namespace** can have one or more **namespaces** inside of it.  
> A **namespace** can _require_ another **namespace** without being inside it or containing it.  
> A collection of **namespaces** in .Net is often labeled as an **API** and/or a **SDK**.  
> A **PCL** is an **API/Interface/Library** that is meant to provide a intersection between different platforms that are using the **.Net Framework**.  
> A **(insert random acronym)** is a **(insert random verb)** using **(redefine something in your own words)** because **(Microsoft handles documentation standards as well as the Church has handled versions of the Bible.)**  