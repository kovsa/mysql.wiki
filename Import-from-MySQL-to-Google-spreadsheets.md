var address = 'namebase.ru:3306';
var userPwd = 'password';
var db = 'namebase';
var user = 'user';
var instanceUrl = 'jdbc:mysql://' + address;
var dbUrl = instanceUrl + '/' + db;

function readFromTable() {
  var conn = Jdbc.getConnection(dbUrl, user, userPwd);
  var stmt = conn.createStatement();
  stmt.setMaxRows(1000);
  var results = stmt.executeQuery('SELECT count(regid_cons),regid_kr FROM newcons group by regid_kr');
  var numCols = results.getMetaData().getColumnCount();

 var spreadsheet = SpreadsheetApp.getActive();
 var cell = spreadsheet.getSheetByName("mysql").getRange('A2');
  
  var row =0;
  while (results.next()) {
    var rowString = '';
    for (var col = 0; col < numCols; col++) {
      rowString += results.getString(col + 1) + '\t';
      cell.offset(row, col).setValue(results.getString(col +1 ));
    }
    row++
  } ;
  results.close();
  stmt.close();
}