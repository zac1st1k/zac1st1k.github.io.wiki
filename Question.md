```

service.func(request).then(function () {
  var promises = [
    func1(),
    func2(),
  ];
$q.all(promises).then(function () {

var promises = [
  func1(),
  func2(),
];
service.func(request).then(function () {

$q.all(promises).then(function () {
```