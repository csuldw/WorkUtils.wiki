```

<template>
	<div class="g-container">
     <header-select></header-select>
    <div class="g-container-down">
      <div class="g-container-wrap">
        <div class="g-container-sidebar">
          <div class="u-main-left">
            <div class="pagemenus">
              <ul class="pagemenu">
                <li ><a href="#" @click="backToToc" class="anchor-link" onclick="return false" link="#wow1"><span>Data1</span></a></li>
                <li ><a href="#" @click="backToToc" class="anchor-link" onclick="return false" link="#wow2"><span>Data2</span></a></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
      <div class="g-container-content">
        <div class="containter-right">
          <article class="article-content">
            <a id="wow1">Data1</a>
            <p><strong>免责声明：</strong></p>
            <p></p>
            <p><strong>隐私原则：</strong></p>
            <p></p>
            <ol>
              <li>只有透露你的个人资料，才能提供您所要求的产品和服务；</li>
              <li>我们需要听从法庭传票、法律命令或遵循法律程序；</li>
              <li>我们发现你违反了MLZero已发布的条款或声明。</li>
            </ol>
            <h2><a id="wow2">Data</a></h2>
            <p><strong>免责声明：</strong></p>
          </article>
        </div>

      </div>
    </div>
    <footer-select></footer-select>
	</div>
</template>

<script>
import '../assets/css/grid.styl'; //引入外部css
import header from './base/header.vue';
import footer from './base/footer.vue';

export default {
  components: {
    'header-select': header,
    'footer-select': footer
  },
	data () {
		return {
		}
	},
	computed: {
	},
  mounted() {
    this.scrollAction();
  },
  methods: {
    scrollAction : function () {
      //绑定滚动条事件
      // let wrapHeight = $('.g-container-wrap div').get(0).offsetHeight
      $(window).bind("scroll", function () {
        var sTop = $(window).scrollTop();
        var sTop = parseInt(sTop);
        // var containerWrap = document.getElementById("container-wrap");
        var wrapHeight = $('.g-container-wrap div').get(0).offsetHeight;
        console.log(sTop,"----", wrapHeight)
        if (sTop > wrapHeight) {
          let obj = $(".u-post-right");
          obj.css({"display": "none"});
        } else if(sTop >= 100 ) {
          let obj = $(".u-main-left")
          let sideWidth = obj.css("width");
          console.log("111-", sideWidth)
          obj.css({"display": "block"});
          obj.css({"left": "none"});
          obj.css({"position": "fixed", "top": "0px", "width": sideWidth});
        } else {
          let obj = $(".u-main-left");
          obj.css({"position": "relative", "top": "0px"});
        }
      });
    },
    backToToc : function () {
      $(".anchor-link").click(function() {
        $("html,body").animate({scrollTop: $($(this).attr("link")).offset().top}, 500);
      });
    },
  }
}
</script>

<style scoped>
  .u-main-left {
    border: 1px solid #eaeaea;
    min-height: 200px;
  }

</style>
```