# 📋  게시물 그룹 관리 페이지

### 📊 포트폴리오 차트

### 💻 code

<details>
<summary>AdminMapper.xml</summary>

```
<!-- 포트폴리오 chart -->
	<select id="boardChartDay" resultType="Map">
		select
		dayname(board_date)
		as day,
		count( dayname(board_date)) as cnt
		from tbl_board
		where
		board_date >= date(now()) - interval 7 day
		group by dayname(board_date)
		order by case
		when day='Monday' then 2
		when day='Tuesday' then 3
		when
		day='Wednesday' then 4
		when day='Thursday' then 5
		when day='Friday' then
		6
		when day='Saturday' then 7
		when day='Sunday' then 1
		end asc;
	</select>

	<select id="boardChartMonth" resultType="Map">
		select
		monthname(board_date) as mon, count(board_number) as monCnt from
		tbl_board tsc
		group by monthname(board_date)
		order by case
		when
		mon='January' then 1
		when mon='February' then 2
		when mon='March' then 3
		when mon='April' then 4
		when mon='May' then 5
		when mon='June' then 6
		when mon='July' then 7
		when mon='August' then 8
		when mon='September'
		then 9
		when mon='October' then 10
		when mon='November' then 11
		when
		mon='December' then 12
		end asc;
	</select>
```
</details>

<details>
<summary>AdminFrontController.java</summary>

```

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
		case "/admin/boardChart.ad":
			new adminBoardChartOk().execute(req,resp);
			break;
		case "/admin/boardMonthChart.ad":
			new adminBoardMonthChartOk().execute(req,resp);
			break;
		
		}
	}
}


```
</details>

<details>
<summary>AdminDAO.java</summary>

```
//차트 board
	public List<Map<String, Integer>> boardChartDay() {
	    return sqlSession.selectList("admin.boardChartDay");
	}
	
	public List<Map<String, Integer>> boardChartMonth() {
		return sqlSession.selectList("admin.boardChartMonth");
	}

```

</details>

<details>
<summary>AdminBoardProgress.js</summary>

```
var dayBoardChart = document.getElementById('day-board-chart');
var monthBoardChart = document.getElementById('month-board-chart');
Chart.defaults.font.size = 16;
Chart.defaults.font.family = 'Pretendard';

var daylist = [];
var cntlist = [];

var MonthList = [];
var MonthCnt = [];

function chartAjax() {
	$.ajax({
		url: '/admin/boardChart.ad',
		type: 'post',
		dataType: 'json',
		success: function(chart) {

			$.each(chart, function() {
				daylist.push(this["day"])
				cntlist.push(this["cnt"])
				
			})
			
			console.log(daylist);
			console.log(cntlist);
			


			const ctx = document.getElementById('day-board-chart').getContext('2d');
			const myChart = new Chart(ctx, {
				type: 'line',
				data: {
					labels: daylist,
					datasets: [
						{
							type: 'line',
							label: '포트폴리오 등록 수',
							data: cntlist,
							backgroundColor: 'rgba(53, 162, 263, 0.5)',
							borderColor: 'rgb(53, 162, 263)',
							borderRadius: 10,
							borderWidth: 3
						},
						
					]
				},
				options: {
					responsive: false,
					scales: {
						y: {
							beginAtZero: true,
							suggestedMax: 30,
							max: 30
						}
					}
				}
			});
			

		},
		error: function() {
			alert("통신 실패");
		}
	});
}


function MonChartAjax() {
	$.ajax({
		url: '/admin/boardMonthChart.ad',
		type: 'post',
		dataType: 'json',
		success: function(chartMonth) {

			$.each(chartMonth, function() {
				MonthList.push(this["mon"])
				MonthCnt.push(this["monCnt"])
				
			})
			
			console.log(daylist);
			console.log(cntlist);
			


			const ctx2 = document.getElementById('month-board-chart').getContext('2d');
			const myChart2 = new Chart(ctx2, {
				type: 'line',
				data: {
					labels: MonthList,
					datasets: [
						{
							type: 'line',
							label: '포트폴리오 등록 수',
							data: MonthCnt,
							backgroundColor: 'rgba(53, 162, 263, 0.5)',
							borderColor: 'rgb(53, 162, 263)',
							borderRadius: 10,
							borderWidth: 3
						},
						
					]
				},
				options: {
					responsive: false,
					scales: {
						y: {
							beginAtZero: true,
							suggestedMax: 150,
							max: 150
						}
					}
				}
			});
			

		},
		error: function() {
			alert("통신 실패");
		}
	});
}

chartAjax();
MonChartAjax();


```

</details>


### 일별을 기준으로 데이터를 가져옵니다.
<details>
<summary>adminBoardChartOk .java</summary>

```

public class adminBoardChartOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		Gson gson = new Gson();

		JsonArray chart = new JsonArray();
		JsonArray chartMonth = new JsonArray();

		List<Map<String, Integer>> chartList = adminDAO.boardChartDay();

		System.out.println(chartList);
		
		adminDAO.boardChartDay().stream()
		.map(gson::toJson)
		.map(JsonParser::parseString)
		.forEach(chart::add);
		
		
		resp.setContentType("application/json; charset=utf-8");
		PrintWriter out = resp.getWriter();
		out.print(chart.toString());
		out.close();

	}

}


```

</details>


### 월별 성별을 기준으로 데이터를 가져옵니다.
<details>
<summary>adminBoardMonthChartOk.java</summary>

```

public class adminBoardMonthChartOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		Gson gson = new Gson();

		JsonArray chartMonth = new JsonArray();

		List<Map<String, Integer>> chartList = adminDAO.boardChartMonth();

		System.out.println(chartList);

		adminDAO.boardChartMonth().stream().map(gson::toJson).map(JsonParser::parseString).forEach(chartMonth::add);

		resp.setContentType("application/json; charset=utf-8");
		PrintWriter out = resp.getWriter();
		out.print(chartMonth.toString());
		out.close();
	}

}


```

</details>


### 📷 View

<details>
<summary>스터디 그룹 차트 이미지</summary>

![보드 차트](https://github.com/dafssdf/JSP_Portfoilo/assets/95078635/b577dedb-7865-4298-a158-ca55f072bc7e)

</details>

***

### 📂 스터디 그룹 관리(조회,삭제,정렬,검색,페이징)

### 💻 code

<details>
<summary>AdminMapper.xml</summary>

```
<!--포트폴리오 게시판 -->
	<!--포트폴리오 리스트 검색 -->
	<select id="boardList" parameterType="Map"
		resultType="AdminBoardVo">
		select tb.board_number ,tb.board_title
		,tb.board_date,tb.board_content,tb.board_read_count,tm.member_id,tm.member_nickname
		from tbl_board tb join tbl_member tm on tb.member_number =
		tm.member_number
		order by tb.board_number asc limit
		#{startRow},#{rowCount}
	</select>

<!--포트폴리오 최신순 정렬  -->
	<select id="boardListDesc" parameterType="Map"
		resultType="AdminBoardVo">
		select tb.board_number ,tb.board_title
		,tb.board_date,tb.board_content,tb.board_read_count,tm.member_id,tm.member_nickname,
		tmp.profile_system_name
		from tbl_board tb join tbl_member tm on
		tb.member_number =
		tm.member_number
		left join tbl_member_profile tmp on
		tb.member_number = tmp.member_number order by tb.board_number desc
		limit
		#{startRow},#{rowCount}
	</select>

<!-- 포트폴리오 개수 -->
	<select id="boardTotal" resultType="_int">
		select count(board_number)
		from tbl_board tb
	</select>

<!-- 포트폴리오 삭제 -->
	<delete id="boardDelete" parameterType="_int">
		delete from tbl_board
		where board_number = #{boarNumber};
	</delete>

<!--포트폴리오 검색  -->
	<select id="boardSearch" resultType="AdminBoardVo"
		parameterType="SearchVO">
		select tb.board_number
		,tb.board_title
		,tb.board_date,tb.board_read_count,tm.member_id,tm.member_nickname
		from tbl_board tb join tbl_member tm on
		tb.member_number =
		tm.member_number where member_id like concat('%', #{searchText}, '%')
		order by
		tb.board_number asc limit
		#{startRow},#{rowCount}
	</select>

<!-- 포트폴리오 검색 개수  -->
	<select id="boardSearchTotal" resultType="_int">
		select
		count(board_number) from tbl_board tb join tbl_member tm on
		tm.member_number = tb.member_number
		where tm.member_id like concat('%', #{searchText}, '%')
	</select>

	<!--스터디 그룹 -->

```
</details>

<details>
<summary>AdminFrontController.java</summary>

```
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
		case "/admin/adminBoardListOk.ad":
			new adminBoardListOk().execute(req,resp);
			break;
		case "/admin/adminBoardDeleteOk.ad":
			new adminBoardDeleteOk().execute(req,resp);
			break;
		case "/admin/adminBoardSearchOk.ad":
			new adminBoardSearchOk().execute(req,resp);
			break;
		}
	}
}


```
</details>

<details>
<summary>AdminDAO.java</summary>

```
//	포트폴리오
	public List<AdminBoardVO> boardList(Map<String,Integer> pageMap) {
		return sqlSession.selectList("admin.boardList",pageMap);
	}
	
	public List<AdminBoardVO> boardListDesc(Map<String,Integer> pageMap) {
		return sqlSession.selectList("admin.boardListDesc",pageMap);
	}
	
	public int boardTotal() {
		return sqlSession.selectOne("admin.boardTotal");
	}
	
	public void boardDelete(int boardNumber) {
		sqlSession.delete("admin.boardDelete",boardNumber);
	}
	
	public List<AdminBoardVO> boardSearch(String memberId) {
		return sqlSession.selectList("admin.boardSearch",memberId);
		
	}
	
	public int boardSearchTotal(String memberId) {
		return sqlSession.selectOne("admin.boardSearchTotal",memberId);
	}
	
	public List<AdminGroupVO> boardSearch(SearchVO searchText) {
		return sqlSession.selectList("admin.boardSearch",searchText);
	}
	
```

</details>

### 조회,검색,페이징,삭제

<details>
<summary>adminBoardListOk.java</summary>

```
public class adminBoardListOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO =  new AdminDAO();
		AdminBoardVO adminBoardVO = new AdminBoardVO();
		List<AdminBoardVO> boardList = null;
		
		int total = adminDAO.boardTotal();
		
		String temp = req.getParameter("page");
		String desc = req.getParameter("order");
		String search = req.getParameter("search");
		String memberId = req.getParameter("memberId");
		
		int page = temp == null ? 1 : Integer.valueOf(temp);
		
		int rowCount = 10;
		
		int pageCount = 5;
		
		int startRow = (page-1)*rowCount;
		
		int endPage = (int)(Math.ceil(page/(double)pageCount)*pageCount);
		
		int startPage = endPage - (pageCount -1);
		
		int realEndPage = (int)Math.ceil(total / (double)rowCount);
		
		endPage = endPage > realEndPage ? realEndPage : endPage;
		
		boolean prev = startPage >1;
		boolean next= endPage != realEndPage;
		
		
		
		Map<String,Integer> pageMap = new HashMap<String, Integer>();
		pageMap.put("startRow", startRow);
		pageMap.put("rowCount", rowCount);
		
		
		if(desc == null) {
			boardList = adminDAO.boardList(pageMap);
		}else {
			boardList = adminDAO.boardListDesc(pageMap);
		}
		

		System.out.println(boardList);
		
		req.setAttribute("boardList", boardList);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);
		req.setAttribute("total", total);
		
		req.getRequestDispatcher("/app/admin/adminBoardCheck.jsp").forward(req, resp);
	}

}


```

</details>

<details>
<summary>adminBoardSearchOk.java</summary>

```

public class adminBoardSearchOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		List<AdminGroupVO> boardList = null;
		SearchVO searchVO = new SearchVO();
		

		String temp = req.getParameter("page");
		String desc = req.getParameter("order");
		String memberId = req.getParameter("memberId");
		searchVO.setSearchText(req.getParameter("memberId")); 
		
		int total = adminDAO.boardSearchTotal(memberId);

		int page = temp == null ? 1 : Integer.valueOf(temp);

		int rowCount = 10;

		int pageCount = 5;

		int startRow = (page - 1) * rowCount;

		int endPage = (int) (Math.ceil(page / (double) pageCount) * pageCount);

		int startPage = endPage - (pageCount - 1);

		int realEndPage = (int) Math.ceil(total / (double) rowCount);

		endPage = endPage > realEndPage ? realEndPage : endPage;

		boolean prev = startPage > 1;
		boolean next = endPage != realEndPage;

		Map<String, Integer> pageMap = new HashMap<String, Integer>();
		searchVO.setStartRow(startRow);
		searchVO.setRowCount(rowCount);
		System.out.println(searchVO);

		
		boardList = adminDAO.boardSearch(searchVO);
		
		System.out.println(boardList);
		System.out.println(total);
		req.setAttribute("boardList", boardList);
		req.setAttribute("page", page);
		req.setAttribute("startPage", startPage);
		req.setAttribute("endPage", endPage);
		req.setAttribute("prev", prev);
		req.setAttribute("next", next);
		req.setAttribute("total", total);


		req.getRequestDispatcher("/app/admin/adminBoardCheck.jsp").forward(req, resp);
	}

}


```

</details>

<details>
<summary>adminBoardDeleteOk.java</summary>

```
public class adminBoardDeleteOk implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		AdminDAO adminDAO = new AdminDAO();
		
		int boardNumbrer = Integer.valueOf(req.getParameter("boardNumber")); 
		adminDAO.boardDelete(boardNumbrer);
		
//		resp.sendRedirect("/admin/adminBoardCheckOk.ad");
	}

}

```
</details>

<details>
<summary>adminBoardCheck.js</summary>

```
var $boardSearchInput = $('.board-search input');
var $boardAlign01 = $('.align01');
var $boardAlign02 = $('.align02');
var $boardDelete = $('.delete');



var boardTmp;
var page;

var total = $('.cafe-count').text();


var rowCount = 10;

var pageCount = 5;

var startRow = (parseInt(page) - 1) * rowCount;

var endPage = parseInt(Math.ceil(parseInt(page) / parseFloat(pageCount)) * pageCount);

var startPage = endPage - (pageCount - 1);

var realEndPage = parseInt(Math.ceil(total / parseFloat(rowCount)));

var endPage = endPage > realEndPage ? realEndPage : endPage;


window.onload = function() {
	$('.board-search .material-symbols-outlined').css('color', '#65619E')
	$(this).css('border', '1px solid #65619E');
};
// 검색창 클릭 시 css 변화
$boardSearchInput.on('focus', function() {
	$('.board-search .material-symbols-outlined').css('color', '#65619E')
	$(this).css('border', '1px solid #65619E');
});
$boardSearchInput.on('blur', function() {
	$('.board-search .material-symbols-outlined').css('color', '#bdbdbd')
	$(this).css('border', '1px solid #bdbdbd');
});

if (boardTmp == 1) {
	$boardAlign01.children().css('color', '#000000');
	$boardAlign01.children('material-symbols-outlined').css('color', '#65619E');
	$boardAlign02.children().css('color', '#bdbdbd');
}

if (boardTmp == 2) {
	$boardAlign02.children().css('color', '#000000');
	$boardAlign02.children('material-symbols-outlined').css('color', '#65619E');
	$boardAlign01.children().css('color', '#bdbdbd');
}



// 정렬 버튼 클릭 시 css 변화
$boardAlign01.on('click', function() {
	$.ajax({
		type: "GET", //전송방식을 지정한다 (POST,GET)
		url: '/admin/adminBoardListOk.ad',//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
		dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
		error: function() {
			alert("통신실패!!!!");
		},
		success: function(Parse_data) {
			$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
			//alert("통신 데이터 값 : " + Parse_data);
		}

	});
	boardTmp = 1;
})
$boardAlign02.on('click', function() {
	$.ajax({
		type: "GET", //전송방식을 지정한다 (POST,GET)
		url: '/admin/adminBoardListOk.ad?order=desc',//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
		dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
		error: function() {
			alert("통신실패!!!!");
		},
		success: function(Parse_data) {
			$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
			//alert("통신 데이터 값 : " + Parse_data);
		}

	});
	boardTmp = 2;

})

//삭제
$(document).each(function() {
	$('.board-table > tbody').on('click', '.delete', function() {
		/*var isDelete = confirm('해당 회원 데이터를 삭제하시겠습니까?');
		console.log($(this).prop("id"));
		if (isDelete == true) {
			$(this).parent().parent().hide();
		}*/
		let boardNumber = $(this).prop("id");
		console.log(boardNumber);
		$.ajax({
			type: "GET",
			url: "/admin/adminBoardDeleteOk.ad",
			data: { boardNumber: boardNumber },
			success: function() {
				//alert("삭제되었습니다.");
				location.reload();
			},
			error: function() {
				//alert("통신 실패");
			}
		});
	})
});

//검색
$('.board-search > form > button').on('click', function() {
	var memberId = $('.board-search > form > input').val();
	$.ajax({
		type: "GET",
		url: "/admin/adminBoardSearchOk.ad",
		data: { memberId: memberId },
		success: function(Parse_data) {
			$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
			//alert("통신 데이터 값 : " + Parse_data);
			$('.board-search > form > input').val(memberId);
		},
		error: function() {
			alert("통신 실패");
		}
	});
	boardTmp = 3;
})



//페이징
console.log(boardTmp);
$('#paging').on('click', ".pageBtn", function() {

	page = $(this).text().trim()


	console.log($(this).text().trim());
	if (boardTmp == 1  || boardTmp == undefined) {

		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?page=' + $(this).text().trim(),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
			}

		});
	} else if (boardTmp == 2) {
		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?order=desc&page=' + $(this).text().trim(),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
			}

		});
	} else {
		var memberId = $('.board-search > form > input').val();
		$.ajax({
			type: "GET",
			url: "/admin/adminBoardSearchOk.ad?page=" +$(this).text().trim(),
			data: { memberId: memberId },
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
				$('.board-search > form > input').val(memberId);
			},
			error: function() {
				alert("통신 실패");
			}
		});
	}
});


//prev버튼
$('#paging').on('click', ".prev", function() {
	if (boardTmp == 1 ||boardTmp == undefined) {

		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?page=' + (startPage - 1),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				//alert("통신 데이터 값 : " + Parse_data);
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
			}

		});
	} else if (boardTmp == 2) {
		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?order=desc&page=' + (startPage - 1),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
			}

		});
	} else {
		var memberId = $('.board-search > form > input').val();
		$.ajax({
			type: "GET",
			url: "/admin/adminBoardSearchOk.ad?page=" +(startPage - 1),
			data: { memberId: memberId },
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
				$('.board-search > form > input').val(memberId);
			},
			error: function() {
				alert("통신 실패");
			}
		});
	}
});


//next
$('#paging').on('click', ".next", function() {
	if (boardTmp == 1 || boardTmp == undefined) {

		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?page=' + (endPage + 1),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
			}

		});
	} else if (boardTmp == 2) {
		$.ajax({
			type: "GET", //전송방식을 지정한다 (POST,GET)
			url: '/admin/adminBoardListOk.ad?order=desc&page=' + (endPage + 1),//호출 URL을 설정한다. GET방식일경우 뒤에 파라티터를 붙여서 사용해도된다.
			dataType: "text",//호출한 페이지의 형식이다. xml,json,html,text등의 여러 방식을 사용할 수 있다.
			error: function() {
				alert("통신실패!!!!");
			},
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
			}

		});
	}else {
		var memberId = $('.board-search > form > input').val();
		$.ajax({
			type: "GET",
			url: "/admin/adminBoardSearchOk.ad?page=" +(endPage + 1),
			data: { memberId: memberId },
			success: function(Parse_data) {
				$("#list-content").html(Parse_data); //div에 받아온 값을 넣는다.
				//alert("통신 데이터 값 : " + Parse_data);
				$('.board-search > form > input').val(memberId);
			},
			error: function() {
				alert("통신 실패");
			}
		});
	}
});

```

</details>

### 📷 View

<details>
<summary>그룹 관리 페이지</summary>

![보트 관리 조회](https://github.com/dafssdf/JSP_Portfoilo/assets/95078635/1b9da668-7b8c-47f7-9d4a-4dcb61c21fb8)

</details>

***
