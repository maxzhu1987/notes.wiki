E.X.

location like 'xyz-abc'


method :
var da = pm.response.headers.get("Location")

pm.test('source is correct',function(){
   var regex = /^\W{3}-abc/;
   let source =da.split("source=")[1].split("&")[0]
   pm.expect(regex.test(source));

})