# 📋 FAQ 페이지

### 📂 FAQ 관리(등록,수정,삭제)

### 💻 code

<details>
<summary>AdminMapper.xml</summary>

```sql
<!--faq 게시판 -->
//faq 조회
	<select parameterType="map" resultType="FaqDTO" id="faqList">
		select
		faq_number, faq_title, faq_content, faq_date, admin_number
		from tbl_faq
		limit
		#{startRow},#{rowCount}
	</select>
//faq 개수
	<select id="faqTotal" resultType="_int">
		select count(faq_number) from
		tbl_faq;
	</select>

//faq 작성
	<insert id="faqWrite" parameterType="faqDTO">
		insert into tbl_faq
		(faq_title, faq_content, admin_number)
		values(#{faqTitle},
		#{faqContent}, #{adminNumber});
	</insert>
//해당 관리자 이름으로 번호 조회
	<select id="adminNumber" parameterType="string"
		resultType="_int">
		select admin_number from tbl_admin where admin_nickname =
		#{adminNickname}
	</select>
//관리자 번호로 작성한 게시물 조회
	<select id="faqSelect" parameterType="_int" resultType="FaqDTO">
		select
		faq_number, faq_title, faq_content, faq_date,
		admin_number
		from tbl_faq
		where faq_number = #{faqNumber};
	</select>
//faq 게시물 수정
	<update id="faqUpdate" parameterType="FaqDTO">
		update tbl_faq
		set
		faq_title= #{faqTitle}, faq_content= #{faqContent}, admin_number=
		#{adminNumber}
		where faq_number=#{faqNumber}
	</update>
//faq 게시물 삭제
	<delete id="faqDelete" parameterType="_int">
		delete from tbl_faq where
		faq_number = #{faqNumber}
	</delete>

```
</details>

<details>
<summary>AdminFrontController.java</summary>

```java
public class AdminFrontController extends HttpServlet{
	
	@Override
	protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	} 
	
	@Override
	protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		doProcess(req, resp);
	} 
	
	protected void doProcess(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		String target = req.getRequestURI().substring(req.getContextPath().length());
		System.out.println(target);
		
		switch(target) {
		case "/admin/faq.ad":
//			req.getRequestDispatcher("/app/admin/faq.jsp").forward(req, resp);
			new adminfaqListOk().execute(req,resp);
			break;
		case "/admin/faqListOk.ad":
			new adminfaqListOk().execute(req,resp);
			break;
		case "/admin/faqWrite.ad":
			req.getRequestDispatcher("/app/admin/faqWrite.jsp").forward(req, resp);
			break;
		case "/admin/faqWriteOk.ad":
			new adminfaqWriteOk().execute(req,resp);
			break;
		case "/admin/faqUpdate.ad":
			new adminUpdate().execute(req,resp);
			break;
		case "/admin/faqUpdateOk.ad":
			new adminFaqUpdateOk().execute(req,resp);
			break;
		case "/admin/faqDeleteOk.ad":
			new adminFaqDeleteOk().execute(req,resp);
			break;
		}
	}
}


```
</details>

<details>
<summary>AdminDAO.java</summary>

```java
//FAQ
	public List<FaqDTO> faqList(Map<String,Integer> pageMap) {
		return sqlSession.selectList("admin.faqList",pageMap);
	}
	
	public int faqTotal() {
		return sqlSession.selectOne("admin.faqTotal");
	}
	
	public void faqWrite(FaqDTO faqDTO) {
		sqlSession.insert("admin.faqWrite", faqDTO);
	}
	
	public int adminNumber(String adminNickname) {
		return sqlSession.selectOne("admin.adminNumber",adminNickname);
	}
	
	public List<FaqDTO> faqSelect(int faqNumber) {
		return sqlSession.selectList("admin.faqSelect",faqNumber);
	}
	
	public void faqUpdate(FaqDTO faqDTO) {
		sqlSession.update("admin.faqUpdate",faqDTO);
	}
	
	public void faqDelete(int faqNumber) {
		sqlSession.delete("admin.faqDelete",faqNumber);
	}
	
```

</details>

### FAQ 조회,등록,수정,삭제

<details>
<summary>adminfaqListOk.java</summary>

```java
public class adminfaqListOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		List<FaqDTO> faqlist = null;
		
		int total = adminDAO.faqTotal();

		String temp = req.getParameter("page");
		

		int page = temp == null ? 1 : Integer.valueOf(temp);

		int rowCount = 5;

		int pageCount = 5;

		int startRow = (page - 1) * rowCount;

		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);

		int startPage = endPage - (pageCount - 1);

		int realEndPage = (int) Math.ceil(total / (double) rowCount);

		endPage = endPage > realEndPage ? realEndPage : endPage;

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;

		Map<String, Integer> pageMap = new HashMap<String, Integer>();
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		System.out.println(pageMap);

		faqlist = adminDAO.faqList(pageMap);	
			
		System.out.println(faqlist);
//		faqlist.get(0).getAdminNumber();
		
		req.setAttribute("faqlist", faqlist);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);
		req.setAttribute("total", total);


		req.getRequestDispatcher("/app/admin/faq.jsp").forward(req, resp);
	}

}



```

</details>

<details>
<summary>adminfaqWriteOk.java</summary>

```java

public class adminfaqWriteOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		FaqDTO faqDTO = new FaqDTO();
		HttpSession session = req.getSession();
		String adminNickname =(String) session.getAttribute("adminNickname");
		System.out.println(adminNickname);
		
		
		faqDTO.setFaqTitle(req.getParameter("cafeTitle"));
		faqDTO.setFaqContent(req.getParameter("editordata"));
		faqDTO.setAdminNumber(adminDAO.adminNumber(adminNickname));
		
//		System.out.println(adminDAO.adminNumber(adminNickname));
		System.out.println(faqDTO);
		adminDAO.faqWrite(faqDTO);
		
		resp.sendRedirect("/admin/faqListOk.ad");
		
	}

}



```

</details>

<details>
<summary>adminFaqUpdateOk .java</summary>

```java
public class adminFaqUpdateOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		FaqDTO faqDTO = new FaqDTO();
		HttpSession session = req.getSession();
		String adminNickname =(String) session.getAttribute("adminNickname");
		
		faqDTO.setFaqNumber(Integer.valueOf(req.getParameter("faqNumber")));
		faqDTO.setFaqTitle(req.getParameter("cafeTitle"));
		faqDTO.setFaqContent(req.getParameter("editordata"));
		faqDTO.setAdminNumber(adminDAO.adminNumber(adminNickname));
		
//		System.out.println(adminDAO.adminNumber(adminNickname));
		System.out.println(faqDTO);
		adminDAO.faqUpdate(faqDTO);
		
		resp.sendRedirect("/admin/faqListOk.ad");

	}

}

```
</details>

<details>
<summary>adminFaqDeleteOk.java</summary>

```java
public class adminFaqDeleteOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		int faqNumber = Integer.valueOf(req.getParameter("faqNumber"));
		AdminDAO adminDAO = new AdminDAO();
		
		adminDAO.faqDelete(faqNumber);
		
		resp.sendRedirect("/admin/faqListOk.ad");
		
	}

}

```

</details>


<details>
<summary>faq.js</summary>

```JavaScript
 $('.NoticeContent-serviceItemButton').on("click", function () {
    
      $(this).next().toggle();
    $(this).children().children().last().children().animate({rotate:"180deg"}, 300);
  });

var adminNumber;

$('.write').on('click', () => {
   window.location.href = '/admin/faqWrite.ad';
});

$('.NoticeContent-container').on("click",".boardContent-edit",function(){
	faqNumber = $(this).val();
	window.location.href = '/admin/faqUpdate.ad?faqNumber=' + faqNumber;
})


$('.NoticeContent-container').on("click",".boardContent-delete",function(){
	faqNumber = $(this).val();
   window.location.href = '/admin/faqDeleteOk.ad?faqNumber=' + faqNumber;
});



```

</details>


### 📷 View

<details>
<summary>faq 페이지</summary>

![faq 메인](https://github.com/dafssdf/JSP_Portfoilo/assets/95078635/8aa7c75a-cfdd-4833-b1a6-8f5f3b168d84)

</details>

<details>
<summary>faq 등록 페이지</summary>

![faq 등록](https://github.com/dafssdf/JSP_Portfoilo/assets/95078635/63790e89-9029-4bcc-9565-ae10dd6333c3)

</details>

***
