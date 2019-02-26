<!DOCTYPE html>
<html>
<head>
 <title>Registration Status 35</title>
<!-- start of page body --> 
~[wc:guardian_header] 
 <h1>Registration Status 35</h1> 
<!-- start student content --> 
 <div class="box-round"> 
 
 <form action="/~[self.page]?frn=~(studentfrn)" method="POST"
    
<!-- This is a standards driven table. there are no styles, borders, widths and there is a header row--> 
   <table border="0" cellpadding="0" cellspacing="0" class="linkDescList" id="Registration"> 
   <tbody> 
     <tr> 
       <td class="bold">Registration Complete</td> 
       <td>~(decode;~([students.U_STUDENTS_EXTENSION]reg_complete);1;Yes;0;No;NotResponded)<td>
     </tr> 
     <tr> 
       <td class="bold">Registration Status</td> 
       <td>
           <select name="[students.U_STUDENTS_EXTENSION]reg_status" value="">
            <option value="pend">Pending</option>
            <option value="tran">Transfer</option>
            <option value="nr">Not Returning</option>
            <option value="reg">Registered</option>
       </select>
       </td>
     </tr>
     <tr> 
       <td class="bold">Registration Comments</td> 
       <td><textarea rows="5" cols="50"
        name="[students.U_STUDENTS_EXTENSION]reg_comments" >
        </textarea></td>
     </tr> 
     <tr> 
       <td class="bold">Registration Date Complete</td> 
       <td> ~([students.U_STUDENTS_EXTENSION]reg_date)<td>
     </tr>
     <tr> 
       <td class="bold">Student Cell</td> 
       <td><input type="text"
name="[students.U_STUDENTS_EXTENSION]student_cell" value="" size="13"
/><td>
     </tr> 
     <tr> 
       <td class="bold">Student Email</td> 
       <td><input type="text"
name="[students.U_STUDENTS_EXTENSION]student_email" value="" size="13"
/><td>
     </tr>
    </tbody> 
   </table> 

    <div class="button-row">
     <input type="hidden" name="ac" value ="autosendupdate"  />  
      ~[submitbutton]
    </div>
    </form>
 
 </div> 
<!-- end student content --> 
<!-- Sets the navigation highlighting: the value is the ID value of the navigation element you want to highlight--> 
<input id="activeNav" type="hidden" value="#btn-gradesAttendance"/> 
<!-- end of page body --> 
~[wc:guardian_footer] 
</body> 
</html>
