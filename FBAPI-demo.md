<!DOCTYPE html>
<html>

  <head>
    <script   src="https://code.jquery.com/jquery-3.1.0.min.js"   integrity="sha256-cCueBR6CsyA4/9szpPfrX3s49M9vUU5BgtiJj06wt/s="   crossorigin="anonymous"></script>

    <!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous">

    <!-- Optional theme -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap-theme.min.css" integrity="sha384-rHyoN1iRsVXV4nD0JutlnGaslCJuC7uwjduW9SVrLvRYooPp2bWYgmgJQIXwl/Sp" crossorigin="anonymous">

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>

    <script src="https://d3js.org/d3.v4.min.js"></script>

    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.5.8/angular.min.js"></script>
  </head>

  <body>
    <div id="album-container">
      <!-- list of albums -->
      <div class="col-md-3 album-list">
        <p class="album-list-header">Albums</p>
        <div id="album-list-container">
        </div>
      </div>

      <!-- actual pictures of the selected album-->
      <div class="col-md-9 album-main">
      </div>
    </div>
  </body>


  <style>

  html, body{
    height: 100%;
    width: 100%;
    margin: 0;
  }

  #album-container{
    height: 100%;
  }

  .album-list-header{
    text-align: center;
    font-size: 50pt;
  }

  .album-list{
    height: 100%;
   background-color: lightgreen;
  }

  .album-main{
    height: 100%;
  }
  </style>

  <script type="text/javascript" charset="utf-8">
  window.fbAsyncInit = function() {
    FB.init({
      appId      : '948538425257195',
      xfbml      : true,
      version    : 'v2.7'
    });

    this.album_lists = [];
    this.current_album = [];
    $(document).trigger('fbload');
  };

  var CC_USER_ID = '780926205363011';

  var get_albums = function(userid) {
     FB.api(
      "uwcookingclub/albums&access_token=948538425257195|OKEYNgz9w5m40brJViGZR7bAbsQ",
      function (response) {
        
      })
  }

  var bind_pictures = function(pictures) {
    for(p of pictures) {
      console.log(p.source);
    }
  }

  var pictures;

  (function(d, s, id){
     var js, fjs = d.getElementsByTagName(s)[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement(s); js.id = id;
     js.src = "//connect.facebook.net/en_US/sdk.js";
     fjs.parentNode.insertBefore(js, fjs);
   }(document, 'script', 'facebook-jssdk'));

   $(document).on('fbload', function() {

    FB.api(
      "/" + CC_USER_ID + "/albums?access_token=948538425257195|OKEYNgz9w5m40brJViGZR7bAbsQ", function (response) {
      if (response && !response.error) {
        window.album_list = response.data;
        $(document).trigger('gotAlbumList');
      }
    })

   })

   $(document).on('gotAlbumList', function() {
    console.log("got album_list")
    var album_list_div = d3.select("#album-list-container");
    album_list_div.selectAll("button").data(window.album_list).enter().append("button")
    .attr("class", "btn btn-info btn-block album").attr("value", function(d){return d.id;})
    .append("p").text(function (d){ return d.name});
    $(document).trigger('appendedAlbumList');
   });

   $(document).on('appendedAlbumList', function(){
    $('button').click(function (){
      //gets the links for the photos based on the album id
      FB.api(
        "/" + this.value + "/photos?fields=source,picture,link,name&access_token=948538425257195|OKEYNgz9w5m40brJViGZR7bAbsQ",
        function (response) {
          if (response && !response.error) {
            window.current_album = response.data;
            $(document).trigger('albumChanged');
          } else {
            console.log("error", response.error);
          }
        }
      );
     })
   });

   $(document).on('albumChanged', function() {
    d3.select('.album-main').html('');
    d3.select('.album-main').selectAll('img').data(window.current_album).enter().append('img').attr('src', function (d) {
      ;return d.source;
    })
   })

   
  </script>

</html>