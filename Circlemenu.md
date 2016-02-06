###Circlemenu

An menu which hosts a bunch of push buttons
```html
    <div data-type="circlemenu" data-border="square"
         data-item-width="100" data-item-height="45"
         data-circle-radius="50"
         data-direction="vertical"
         class="circlemenu">
        <ul>
          <li>
            <div class="inline">Select</div>
            <div data-type="symbol" data-icon="fa-bars" class="small inline"></div>
          </li>
          <li><div data-type="push" data-device="dummy1" data-set="remoteControl" data-set-on="channel1" data-background-icon="fa-square-o" data-icon="">1</div></li>
          <li><div data-type="push" data-device="dummy1" data-set="remoteControl" data-set-on="channel2" data-background-icon="fa-square-o" data-icon="">2</div></li>
          <li><div data-type="push" data-device="dummy1" data-set="remoteControl" data-set-on="channel3" data-background-icon="fa-square-o" data-icon="">3</div></li>
          <li><div data-type="push" data-device="dummy1" data-set="remoteControl" data-set-on="channel4" data-background-icon="fa-square-o" data-icon="">4</div></li>
        </ul>
    </div>
```

A circle menu for image buttons
```html
    <div data-type="circlemenu" data-border="square"
         data-item-width="100" data-item-height="40"
         data-circle-radius="50"
         data-direction="vertical"
         class="circlemenu">
        <ul>
          <li>
            <div class="inline">Select</div>
            <div data-type="symbol" data-icon="fa-bars" class="small inline"></div>
          </li>
          <li><div data-type="image" data-url="https://upload.wikimedia.org/wikipedia/commons/thumb/d/db/ProSieben_Logo_2015.svg/120px-ProSieben_Logo_2015.svg.png" data-fhem-cmd="set remoteControl channel1"></div></li>
          <li><div data-type="image" data-url="https://upload.wikimedia.org/wikipedia/de/thumb/d/dd/Sat.1_Logo2011.png/200px-Sat.1_Logo2011.png" data-fhem-cmd="set remoteControl channel2"></div></li>
          <li><div data-type="image" data-url="https://upload.wikimedia.org/wikipedia/commons/thumb/4/45/RTL_Logo_2014.svg/300px-RTL_Logo_2014.svg.png" data-fhem-cmd="set remoteControl channel3"></div></li>
          <li><div data-type="image" data-url="https://upload.wikimedia.org/wikipedia/commons/thumb/0/02/ZDF.svg/150px-ZDF.svg.png" data-fhem-cmd="set remoteControl channel4"></div></li>
        </ul>
    </div>
```