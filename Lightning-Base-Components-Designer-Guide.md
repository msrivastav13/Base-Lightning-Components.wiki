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
    <lightning:button variant="brand" label="Submit" onclick="{! c.handleClick }" />
</aura:component>
```
![screen shot 2016-09-13 at 4 23 52 pm](https://cloud.githubusercontent.com/assets/2276156/18490439/fc1cfe2a-79cf-11e6-8c8c-0227d298b476.png)

**Lightning Button Component** 

```html
<aura:component>
    <lightning:button variant="brand" label="Download" iconName="utility:download" iconPosition="left" onclick="{! c.handleClick }" />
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


