Use this along the reference document from salesforce to take full advantage of declarative Javascript 

In your winter 17 and beyond salesforce instance use **https://[domain]/auradocs** to get the full attribute description and declarative offerings.

This document contains visual guide for the base components 

**Lightning Badge Component**

```html
<aura:component>
    <lightning:badge label="Label" />
</aura:component>
```
![screen shot 2016-09-13 at 4 23 45 pm](https://cloud.githubusercontent.com/assets/2276156/18490346/8c09af66-79cf-11e6-8c7a-b6fca20d0cac.png)

**Lightning Button Variant Component**

```html
<aura:component>
    <lightning:button variant="brand" label="Download" iconName="utility:download" iconPosition="left" onclick="{! c.handleClick }" />
</aura:component>
```
![screen shot 2016-09-13 at 4 23 52 pm](https://cloud.githubusercontent.com/assets/2276156/18490439/fc1cfe2a-79cf-11e6-8c8c-0227d298b476.png)

**Lightning Button Component** 

```html
<aura:component>
    <lightning:button variant="brand" label="Submit" onclick="{! c.handleClick }" />
</aura:component>
```

![screen shot 2016-09-13 at 4 23 59 pm](https://cloud.githubusercontent.com/assets/2276156/18490488/499a7ef2-79d0-11e6-89de-eaa4915f80ca.png)

**Button Group**
```html
<aura:component>
    <lightning:buttonGroup>
        <lightning:button label="Refresh" />
        <lightning:button label="Edit" />
        <lightning:button label="Save" />
    </lightning:buttonGroup>
</aura:component>
```


![screen shot 2016-09-13 at 4 24 08 pm](https://cloud.githubusercontent.com/assets/2276156/18490570/8d7c224c-79d0-11e6-9200-141fac7a128e.png)


**Button Icon**

```html
<aura:component>
    <lightning:buttonIcon iconName="utility:close" variant="bare" onclick="{! c.handleClick }" alternativeText="Close window." />
</aura:component>
```


![screen shot 2016-09-13 at 4 24 20 pm](https://cloud.githubusercontent.com/assets/2276156/18490625/ca6c4132-79d0-11e6-8066-33db4c0b5290.png)

**Button Menu**
```html
<aura:component>
    <lightning:buttonMenu alternativeText="More options" onselect="{! c.doSomething }">
        <lightning:menuItem label="Menu Item One"   value="1" />
        <lightning:menuItem label="Menu Item Two"   value="2" />
        <lightning:menuItem label="Menu Item Three" value="3" />
        <lightning:menuItem label="Menu Item Four"  value="4" disabled="true" />
    </lightning:buttonMenu>
</aura:component>
```

![screen shot 2016-09-13 at 4 25 27 pm](https://cloud.githubusercontent.com/assets/2276156/18490767/6bf8750c-79d1-11e6-9558-7da2bf553b80.png)

**Card Component**

```html
<aura:component>
    <lightning:card footer="Card Footer">
        <aura:set attribute="title">
            <lightning:badge label=”Hello”/>
        </aura:set>
        <aura:set attribute=”actions”>
            <lightning:button label="New"/>
        </aura:set>
            Card Body (custom component)
    </lightning:card>
</aura:component>
```

![screen shot 2016-09-13 at 4 25 52 pm](https://cloud.githubusercontent.com/assets/2276156/18490830/b02f209a-79d1-11e6-9c2a-8884b2954a33.png)

**Formatted Date Time**
```html
Displays: 8/2/2016

<aura:component>
    <lightning:formattedDate value="1470174029742" />
</aura:component>
    
Displays: Tuesday, Aug 02, 16

<aura:component>
    <lightning:formattedDate value="1470174029742" year="2-digit" month="short" day="2-digit" weekday="long"/>
</aura:component>
    
Displays: 8/2/2016, 3:15 PM PDT

<aura:component>
    <lightning:formattedDate value="1470174029742" year="numeric" month="numeric" day="numeric"  hour="2-digit" minute="2-digit" timeZoneName="short" />
</aura:component>
```


![screen shot 2016-09-13 at 4 26 44 pm](https://cloud.githubusercontent.com/assets/2276156/18491522/cbe8083a-79d4-11e6-91ca-cab0e8df966b.png)

Formatted Number 

```html
<aura:component>
    <lightning:formattedNumber value="5000" style="currency" currency="USD" />
</aura:component>
In this example the formatted number displays as 50%.

<aura:component>
    <lightning:formattedNumber value="0.5" style="percent" />
</aura:component>
```
![screen shot 2016-09-13 at 4 26 53 pm](https://cloud.githubusercontent.com/assets/2276156/18491744/e3bd9d16-79d5-11e6-9aef-f5501db3193d.png)

**Lightning Icon Component**

```html
<aura:component>
    <lightning:icon iconName="action:approval" size="large" alternativeText="Indicates approval"/>
</aura:component>
```


![screen shot 2016-09-13 at 4 26 58 pm](https://cloud.githubusercontent.com/assets/2276156/18491783/22448ae0-79d6-11e6-92b8-da477d454ff7.png)

**Input**

Input Component Number:

```html
    <lightning:input type="number" name="ItemPrice" 
    label="Price" value="12345" formatter="currency"/>
```

![screen shot 2016-09-13 at 4 27 09 pm](https://cloud.githubusercontent.com/assets/2276156/18491951/e2039308-79d6-11e6-807a-5582a16f3fdd.png)

  Input Component Email :    
 ```html 
    <lightning:input type="email " name="Email" 
    label="Email" />
   ```
  Input Component Password :

```html    
    <lightning:input type="password" name="password" 
    label="Password" value="12345" formatter="currency"/>
```
   Input Component Phone:

```html   
    <lightning:input type="tel" name="Phone" 
    label="Phone" value="" />
```

   Input Component checkbox :

 ```html 
    <lightning:input type="checkbox" name="checkbox " 
    label="Checkbox " value="" />
 ```
![screen shot 2016-09-13 at 4 27 29 pm](https://cloud.githubusercontent.com/assets/2276156/18491961/f32f784a-79d6-11e6-964d-cfda358d8009.png)

  Input Component toggle  :  

```html 
    <lightning:input type="toggle" name="toggle" 
    label="Toggle" value="" />
 ```
    
![screen shot 2016-09-13 at 4 27 34 pm](https://cloud.githubusercontent.com/assets/2276156/18491979/0788c756-79d7-11e6-8974-808d6b42eaba.png)

Input Component radio :

```html 
    <lightning:input type="radio" name="Radio" 
    label="Radio" value="" />
```

![screen shot 2016-09-13 at 4 27 44 pm](https://cloud.githubusercontent.com/assets/2276156/18491992/16ccb394-79d7-11e6-9aab-8b06df2ae2b3.png)

**Grid Component**

```html
<aura:component>
    <div>
        <lightning:layout>
            <lightning:layoutItem padding="around-small">
                <div>1</div>
            </lightning:layoutItem>
            <lightning:layoutItem padding="around-small">
                <div>2</div>
            </lightning:layoutItem>
            <lightning:layoutItem padding="around-small">
                <div>3</div>
            </lightning:layoutItem>
            <lightning:layoutItem padding="around-small">
                <div>4</div>
            </lightning:layoutItem>
        </lightning:layout>
    </div>
</aura:component>
```

![screen shot 2016-09-13 at 4 28 02 pm](https://cloud.githubusercontent.com/assets/2276156/18492370/ff883314-79d8-11e6-8254-61c042366c28.png)

**Menu Item**

```html
<aura:component>
    <lightning:buttonMenu alternativeText="Toggle menu">
        <lightning:menuItem label="Menu Item 1" value="menuitem1" iconName="utility:table" />
    </lightning:buttonMenu>
</aura:component>
```

![screen shot 2016-09-13 at 4 29 32 pm](https://cloud.githubusercontent.com/assets/2276156/18492574/037d5188-79da-11e6-9a20-738a7bcbb7eb.png)

**Select Component**

```html
<aura:component>
    <lightning:select name="select1" label="Select an item" onchange="{!c.doSomething}">
        <option value="">choose one...</option>
        <option value="1">one</option>
        <option value="2">two</option>
    </lightning:select>
</aura:component>
```

![screen shot 2016-09-13 at 4 28 17 pm](https://cloud.githubusercontent.com/assets/2276156/18492609/2aeb7eb6-79da-11e6-8842-eead835bcf58.png)

**Tab Component**

```html
<aura:component>
    <lightning:tabset>
        <lightning:tab>
            <aura:set attribute="label">
                Item One
                <lightning:icon iconName="utility:connected_apps" />
            </aura:set>
        </lightning:tab>
    </lightning:tabset>
</aura:component>
```

![screen shot 2016-09-13 at 4 28 27 pm](https://cloud.githubusercontent.com/assets/2276156/18492656/69bf02de-79da-11e6-95cb-5d93dc45171d.png)

**TextArea Component**
```html
<lightning:textarea name="myTextArea" value="initial value" 
    label="What are you thinking about?" onchange="{!c.countLength}" />
```

![screen shot 2016-09-13 at 4 28 35 pm](https://cloud.githubusercontent.com/assets/2276156/18492727/c897acca-79da-11e6-8a87-8d4b05cd970e.png)

**Tooltip**

```html
<aura:component>
    The <lightning:tooltip content="World Health Organization"><a href="#">WHO</a></lightning:tooltip> was founded in 1948.
</aura:component>
```
![screen shot 2016-09-13 at 6 58 33 pm](https://cloud.githubusercontent.com/assets/2276156/18494445/28c19ab2-79e4-11e6-8fc0-7e6b8ed20cd8.png)

