*  `<%=path%>/student/getpersoninfo`
   * 返回 当前登录的个人信息

*  `<%=path%>/student/updatepersoninfo`
   * 更新 个人信息  
   * 七个参数姓名：身份证号码，年级，学院，性别，手机号，QQ号（name，idcard，grade，college，sex，telnum，qqnum）
   * 返回修改状态： 返回1 代表修改成功，失败返回失败原因


*  `<%=path%>/student/updatepassword  ` 
   * 修改 密码 
   * 两个参数：原密码，新密码（pw，repw）  
   * 返回修改状态：0密码格式不符合要求。1原密码不正确。2新密码与原密码一致。3密码已经修改成功，您需要重新登录。

*  `<%=path%>/student/addnewcourse  `
   * 列出当前学期所有待选课程  
   * 返回：一个bootstrap-treeview josn树，这个josn不用自己解析，回调函数需要自己写，最底部节点有scid属性，下面会用到。

*  `<%=path%>/student/getkcjs `
   * 选课时同步显示的课程大纲与课程介绍 一个参数选课id（scid）  返回两段html组成的json ，第一部分是课程大纲。

*  `<%=path%>/student/subselectcourse`  
   * 选课提交处理 一个参数选课id（scid）  
   * 返回选课提交状态：0出错  1已选待老师确认

*  `<%=path%>/student/cancelcourse` 
   * 取消某门老师未批准的课 一个参数选课id（scid）  
   * 返回取消状态：0出错 1成功

*  `<%=path%>/student/quitcourse` 
   * 退选某门老师已经批准的课，并删除之前提交的所有数据 一个参数选课id（scid）  
   * 返回退选状态：0出错 1成功

*  `<%=path%>/student/getselectcourse` 
   * 获取已选课程  

*  `<%=path%>/student/getselectingcourse` 
   * 获取已选未批准课程 

*  `<%=path%>/student/kcgs` 
   * 返回课程内容目录树json

*  `<%=path%>/student/stu_course` 
   * 返回课程详情
   * 一个参数选课id（scid）

*  `<%=path%>/student/stu_course_homework`
   * 返回返回作业列表 一个参数选课id（scid）

*  `<%=path%>/student/dohomework`
   * 返回某个作业详情
   * 两个参数选课id和作业id（scid，homeworkid）

*  `<%=path%>/student/homeworksubmit`
   * 学生附件上传处理 这块比较复杂，需要结合那个flash控件上传 

*  `<%=path%>/student/stuhwrefresh`
   * 返回某个作业下面附件列表
   * 两个参数选课id和作业id（scid，homeworkid）

*  `<%=path%>/student/downattach`
   * 下载某个作业下面的某一附件
   * 三个参数选课id，作业id，附件名（scid，homeworkid，src）

*  `<%=path%>/student/delattach`
   * 删除某个作业下面的某一附件
   * 三个参数选课id，作业id，附件名（scid，homeworkid，src）
   * 返回删除状态：0出错 1成功

*  `<%=path%>/student/courdir`
   * 列出某级目录下（教师课程内容）或（学生课程资源）的文件
   * 两个参数选课id，由目录id拼凑的相对路径名，附件名（scid，dir）
   * 返回文件数组