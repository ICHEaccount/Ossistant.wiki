## 1. Introduction
### 1.1. Goal
Open Source Intelligence refers to the collection and analysis of information about an open source, which usually includes blogs, social media, news articles, or statistical datas provided by government agencies. If an investigator uses OSINT, there are activities such as collecting details of the criminal's activities in the online community or tracking phishing sites opened by the criminal.

ABC makes it easy for investigators unfamiliar with OSINT investigations to gather and analyze information. It collects information from across the web in one place and shows it in graphs to show relationships and the passage of time at a glance. Based on the information you collect, you can be recommended the right tools to get more information and even launch them with a single click on a web page. From collecting information to analyzing it to generating reports, investigators can address all aspects of an OSINT investigation from a web browser.


### 1.2. Main Feature
**OSSISTANT** is a specialized tool for profiling cybercriminals. It helps investigators determine the behavior and identity of suspects.To help you manage and analyze the information you collect, we've built a web dashboard so that all OSINT investigative activities can take place in a web browser. 


- **Manual collection using Extension**  
Simplify manual collection through an investigator's web browser with an extension that allows investigators to collect the data they want directly on their web browser.

- **Automatic collection using OSINT tools**  
Supports automated collection utilizing existing open source OSINT tools. Run the tool with a single click on the web dashboard, view results, and provide relationship and timeline graphs to analyze the data. The data you collect is automatically reflected to help you understand the incident at a glance and track suspect behavior and identity. 

You can learn more about **OSSISTANT**'s features in `3. Terms and structure` and `4. Usage`.

## 2. Installation
### 2.1. Pre-installation
##### Dashboard 
**OSSISTANT** uses local web server for privacy. You can try beta version of dashboard on [ossistant.net](ossistant.net).


##### Browser 
**OSSISTANT** uses Chrome Extension. We recommend using the Chrome browser.

### 2.2. Installation Process
**OSSISTANT** uses Chrome Extension.

1. Download OSSISTANT(beta).zip from the [drive](https://www.google.com/url?q=https%3A%2F%2Fswuo365-my.sharepoint.com%2F%3Au%3A%2Fg%2Fpersonal%2F71126eun_swuo365_onmicrosoft_com%2FEdEqY79AtI1Li9Cs9iovrvUBbBkljyIanJZqilMmXHvYgA%3Fe%3DJ1Szjz&sa=D&sntz=1&usg=AOvVaw3ZffUBF9zTQtgp0fi6Utzo).
2. Unzip OSSISTANT(beta).zip
3. Go to chrome://extensions/
4. At the top right, turn on Developer mode.
5. Click Load unpacked.
6. Find the "extension" folder under the "OSSISTANT (beta)" folder and click on it.
7. Select "Extensions" from the Chrome browser's toolbar and pin the OSSISTANT extension.

## 3. Terms and structure
### 3.1. Terms
- Dashboard: **OSSISTANT** webpage. The dashboard includes the Main page and Case page which are explained below.
- Case: **OSSISTANT** manages data primarily on an case basis. All data contained in an incident is stored independently and does not affect other incidents.
- Label: The criteria by which data is categorized. There are 11 classifications based on the nature of the node. 
- Node: Information that can be visualized as a single item in the relationship network and timeline graph.
- Property: The smallest unit of data defined by **OSSISTANT** that can describe a node.
- Edge: Information that can describe the node and its associations.
- Event: The set of nodes that have relationships with the main nodes, SurfaceUser, DarkUser, Company, and Person, as well as other nodes.

<p align="center">
<img width="579" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/16238715-c1dd-49ed-b693-d1c8a8f15816"/>
</p>
<p align="center">Fig 1. Node level, Property chart</p>

### 3.2. Structure
#### 3.2.1. Main page
This is the first main page you'll see when you access your dashboard. 
> In the beta test, you'll see the beta test banner first. You can access the main page by clicking the Get Started button at the bottom.

You can create and manage cases. You can create cases on the left, and existing cases appear in the case list on the right. By typing desire title, you can search existing cases.

![image-20231114-074505](https://github.com/ICHEaccount/Ossistant/assets/93309715/79d35c36-d186-4420-b0fc-47fc7dd14f40)
<p align="center">Fig 2. Main page</p>

#### 3.2.2. Case page
When you create a new case or select an existing case, you are taken to the case page. The case page is organized into three main sections: the Data pane on the left, the Relationships pane on the top right, and the Timeline pane on the bottom right. 

- Data Panel
    - Data list: Manage the data you've collected. You can add your own data or modify existing data.
    - Run the tool: Apply the tool to the desired data to run it. A notification appears in the bottom right corner when the tool runs successfully or incorrectly.
    - Results list: Displays the tool run information and its results.
    - Report: Export data in excel form. Create report document with visualization graphs.

- Relationships panel: A graphical representation of the relationships between nodes.

- Timeline panel
    - Whole Timeline: Display the timeline on a per-event basis.
    - Suspect Timeline: Display the timeline related to the suspect's actions.
    - Domain Timeline: Display the timeline related to the domain.

![image-20231114-074059](https://github.com/ICHEaccount/Ossistant/assets/93309715/212bba54-f514-48a5-870e-2d065e4e6433)
<p align="center">Fig 3. Case page</p>

#### 3.2.3. Extension
You can use the **OSSISTANT** extension on Chrome browser.

**Pop-up window**
 
This is the pop-up window that appears when you click the extension icon in the top-right corner of your browser. You can create a case or search for and select an existing case.
> :warning: Before collecting data, you must create a new case by clicking the extension at the top of the browser or select an existing case through the case search.

<p align="center">
<img width="250" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/0482efa7-ef62-4d05-b2f5-b5c1f0801072"/>
<img width="250" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/c0f79a0f-63d5-4f91-be55-ae3a7272be94"/>
</p>
<p align="center">Fig 4. Extension's pop-up window</p>

**Context menu**
The context menu is available when you right-click after dragging text on a web page. 

<p align="center">
<img width="250" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/6c88fb99-d45c-4597-8e12-0e808485d027"/>
</p>
<p align="center">Fig 5. Extension's context menu</p>


For sites where dragging is not possible, you can enable drage to select by checking **Developer Tools (F12) -> Settings (F1) -> check Debugger-Disable JavaScript*.

<p align="center">
<img width="250" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/138714958/34496442-58c1-44e3-93ea-27db175ee930">
</p>
<p align="center">Fig 6. Disable JavaScript </p>


## 4. Usage
### 4.1 Case Management

#### 4.1.1 Case Creation

Creating a case can be done from the extension popup or from the dashboard. The following items are required to create a case

- Case name: Enter a name for the case that provides a brief overview of the incident. (Required)
- Case number: You can use the case number assigned when the investigation is opened. (Optional)
- Investigator: Enter the name of the assigned investigator. (Optional)
- Description: Provide a brief description of the incident. (Optional)

<p align="center">
<img width="632" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/7b89bef2-2ccb-4483-8de3-2da80189934e">
</p>
<p align="center">Fig 7. Case creation page</p> 


#### 4.1.2 Case Modification

You can edit case information from the web dashboard main page.

1. Access the web dashboard main page.
2. In the list of cases on the right, find the case you want to modify.
3. <img width="12" alt="edit" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/a3db7bd7-5b67-4418-9e5f-6482374d6ec0"> Press the button to start the modification.
4. <img width="12" alt="check" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/91971d34-7b86-494f-ac53-cf9cf423dae2"> Press the button to save the modified history.

<p align="center">
<img width="604" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/b2c18c77-a4ef-468d-b1fe-6d9cf68ba833">
</p> 
<p align="center">Fig 8. Case in the list.</p>

<p align="center">
<img width="606" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/3aaaac9a-c46b-42d8-bba2-7196d90443de">
</p> 
<p align="center">Fig 9. Case modification</p>


#### 4.1.3 Case deletion

You can delete case information from the web dashboard main page.

1. Access the web dashboard main page.
2. In the list of cases on the right, find the case you want to delete.
3. <img width="12" alt="trasg" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/ce8b392d-1024-4e49-bd8f-9b09017b3c86"> Press the button to delete case.


### 4.2 Collecting data

#### 4.2.1 Adding directly from the dashboard

1. In the data pane on the left, click the data icon. <img width="20" alt="trasg" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/09d6847b-78ad-49ea-97c4-2a7dc3e58182">
2. Select a category for the data you want to generate (there are 11 labels grouped into 3 categories).
3. Select a label for the data you want to generate.
4. ⊕ Press the button.
5. Enter your data and click the Create button. ⚠️The very first item in every data type is a required field.

The generated data is automatically reflected in the Data panel, as well as in the Relationships and Timeline.

<p align="center">
<img width="560" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/7833c3ba-8149-4d94-9119-be390ecd4395">
</p> 
<p align="center">Fig 10. Adding data on a dashboard </p>

#### 4.2.2 Extension

1. Drag to select the content you want to collect on the webpage.
2. Select "Ossistant" from the context menu that appears when you right-click.
3. Select the features you want.

⚠️ Considerations 
- Before collecting extension data, you must create a new case by clicking Extensions at the top of your browser or select an existing case through Case Search.
- After the extension collects data, you will need to refresh to see the data in the dashboard. Press F5 or click the refresh button <img width="12" alt="refresh" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/8d63f4c7-a57c-4d29-a176-bde57c1fbbb6"> at the top. 


#### 4.2.3 Run the tool from the dashboard

1. Click the Tools icon, second from the menu on the left <img width="12" alt="refresh" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/0371890b-3f61-4525-bff0-d783f89f4b58"> 
2. Selecting labels for the data to search
3. Choose an executable tool
4. Select the data to search
5. Run

- Actionable tools (as of beta)

|**Tool**|**Description**|
|:---:|:---:|
|Whois|With a domain as input, you can gather a lot of information about your domain.|
|Maigret|Enter a username to get a list of sites that might have signed up with that name.|
|theHarvester|Find subdomain of given domain.|
|BTC|Search transaction information of given Bitcoin address.|
|Etherscan|Get balance of given Ethereum address.|
|Breached Directory|Search given username/email on breached directory.|

<p align="center">
<img width="569" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/d3e9d351-1821-4258-bb79-f7c76232432c">
</p> 
<p align="center">Fig 11. Run the tool </p>


You can see the results of the run by clicking the 3rd icon in the menu on the left. <img width="12" alt="refresh" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/34d8b76a-0347-4ccd-9c5d-1cea98673b05"> 

> ⚠️ In the beta, you can only run the tool on one piece of data at a time.

<p align="center">
<img width="561" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/e564857c-753f-4700-8050-3a713c6ed6aa">
</p> 
<p align="center">Fig 12. Tool run results </p>

### 4.3 Data management

You can edit and delete data in the Data panel.

#### 4.3.1 Data modification

1. Select the data you want to modify.
2. <img width="8" alt="right" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/982f7b3e-0c1a-4c2d-b6b2-594a8920ae42"> Press the button to go to the data detail view.
3. <img width="12" alt="edit" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/a3db7bd7-5b67-4418-9e5f-6482374d6ec0"> Press the button to start editing.
4. Check to reflect the modifications <img width="12" alt="check" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/91971d34-7b86-494f-ac53-cf9cf423dae2"> Press the button to save the data.

Modifications are automatically reflected in the relationship network and timeline.

#### 4.3.2 Data deletion

1. Select the data you want to delete.
2. <img width="8" alt="right" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/982f7b3e-0c1a-4c2d-b6b2-594a8920ae42"> Press the button to go to the data detail view
3. <img width="12" alt="trasg" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/ce8b392d-1024-4e49-bd8f-9b09017b3c86"> Press the button to delete the data.

<p align="center">
<img width="415" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/93309715/a979905e-0328-4578-a8dc-772e7a1dbd12">
</p> 
<p align="center">Fig 13. Selected data </p>

### 4.4 Relation Graph

The collected data is displayed in the relationship network as nodes. Click on each node to view details in the data pane. Users can create/modify/delete relationships of nodes.
![image-20231114-061728](https://github.com/ICHEaccount/Ossistant/assets/65109465/055db753-09c2-4fde-8d34-181fde18d997)
<p align="center">Fig 14. Relation Graph </p>

#### 4.4.1 Relation creation

**Create with button**

1. Click the **Edit** button at the top of the relationship graph, then click the **Add Edge** icon.
2. Drag nodes to show relationships.

<p align="center">
<img width="266" alt="image" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/9ac44fc4-7edd-4a22-b796-509d1c7f1f6a">
</p> 
<p align="center">Fig 15. Create relation with button </p>

**Create with selecting node**

1. Click the node. When the node is selected, the node label changes to bold.
2. Drag nodes to show relationships.

<p align="center">
<img width="300" alt="image-20231115-080628" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/04fbdf56-9c79-4303-b6d4-10462092f8d2">
</p> 
<p align="center">Fig 16. Create relation with selecting node</p>

#### 4.4.2 Relation Modification

1. When you double-click a relationship, you'll see a red dot at the end of each relationship, as shown below.
2. Modify the relationship by dragging the red dot in the direction of the arrow to the node you want to connect.

<p align="center">
<img width="213" alt="image-20231115-081113" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/644bca96-2fd2-455b-9931-9164bf162e37">
</p> 
<p align="center">Fig 17. Relation modification</p>

#### 4.4.3 Relation Deletion

1. Click the Edit button at the top.
2. Select the relation line. If the relation line is successfully selected, it will be indicated by a red arrow.
3. Click 'Delete selected' to delete the relationship.

<p align="center">
<img width="451" alt="image-20231115-081409" src="https://github.com/ICHEaccount/Ossistant/assets/65109465/651a9b1e-4aeb-4926-b2e3-d72ded5a6ca5">
</p> 
<p align="center">Fig 18. Relation deletion</p>


### 4.5 Timeline

This is a description of the Timeline panel in the lower right-hand corner of the case page. It can be displayed in one of three forms by selecting it from the menu on the left.

#### 4.5.1 Whole Timeline
For the Whole Timeline, data with time information is grouped and visualized among nodes that have at least one and up to two connections with the Company, Person, SurfaceUser, and DarkUser labels. Each group is labeled as Event 1, Event 2, Event 3... and so on.

![image-20231114-061915](https://github.com/ICHEaccount/Ossistant/assets/93309715/037b431b-7f7f-4647-a879-eacf106f1b19)
<p align="center">Fig 19. Whole timline</p>

#### 4.5.2 Suspect Timeline
For the Suspect Timeline, data with time information is grouped and visualized among the nodes directly connected to SurfaceUser and DarkUser (connected once). Each group is bound by the username attribute of the SurfaceUser and DarkUser labels. 

![image-20231114-061934](https://github.com/ICHEaccount/Ossistant/assets/93309715/f177c173-ff11-4b6c-b003-75ec26737762)
<p align="center">Fig 20. Suspect timeline</p>

#### 4.5.3 Domain Timeline
For a domain timeline, when there is a Post node associated with a Domain (label) node, the data is visualized in groups. Each group is bound by the domain property of the Domain node. 

![image-20231114-062115](https://github.com/ICHEaccount/Ossistant/assets/93309715/a3051bc6-753e-45ff-a946-9a541649fc79)
<p align="center">Fig 21. Domain timeline</p>

## 5. Others
### 5.1 FAQ
Q. When collecting data with the extension, if I can't drag to select it, do I need to set the web browser settings for each site?
A. Yes. Each time you access a new site, you'll need to check **Developer Tools (F12) -> Settings (F1) -> Debugger-Disable JavaScript** checkbox. 

### 5.2 Contacts
e-mail: [iche230905@gmail.com](mailto:iche230905@gmail.com)
telegram: [OSSISTANT](https://t.me/+dMt5ycMlu9QzMDA1)
kakao open chat: [OSSISTANT](https://open.kakao.com/o/sFzJLJWf)