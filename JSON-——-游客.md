*  `<%=path%>/guest/getcoulist  `
   * 列出当前学期所有课程列表，GuestController.java下面有getCurrentTerm(),记得修改。
   * 返回：一个josn数组。包含两个字段，cid和课程名

*  `<%=path%>/guest/coudetails `
   * 某门课的课程大纲与课程介绍
   * 一个参数课程id（cid）
   * 返回两段html组成的json ，第一部分是课程大纲。
