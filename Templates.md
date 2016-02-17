## 模版
---

- [[窗口控制|Window control]]
  + [[主菜单|Main menu]]
  + [[数据选择|Data selection]]
    + [[多选|Multiple selection]]

  + [[右键菜单|Right click menu]]
  + [[列表|Lists]]
  + [[结构视图|Structure view]]
  + [[窗口设置|Window settings]]
    + [[模版|Templates]]
      + [[模版管理|Templates Administration]]
      + [[图标|Icons]]
    + [[颜色选择|Color selection]]
    + [[图像选择|Image selection]]
  + [[调试窗口|Debug window]]

---

Many window of type "lists" support templates. With these, various settings can be summarized and stored. The templates are accessible via the beas icon at the bottom right of the window.
 
Affected settings:
- Sorting
- Filtering
- Columns settings (see Window settings)
- Number of max. rows (not in HANA)
- Title-row for print out
- Design (background color, font size)
- Definition of up to 6 additional fields from any table
 
Using templates, in one window various lists and evaluations ca be created. It is very simple to switch between templates. The program opens always the last used template.
To manage templates, the authorization "template" is required.
 
See Authorizations
 
Authorization control
With templates, you can also create authorizations. First, create a standard template, which is available for every employee, who can open the respective window.
1. Define visible fields via right click - Window settings
2. Create New Template and set up filters and sorting if needed
3. Save template and switch to Standard - see Template administration
 
Now, you can create additional templates and enter the users, who may execute the template in Template - Authorization.
If a user clicks the template selection list, only the templates are displayed which the user can access.
 
Note: users with administration rights can access all templates.
 
linktraining
Training unit Templates

---
返回 [[主页|Home]]