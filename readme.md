<!-- Custom styling for the below SVG -->
<style>
a[href] > rect {
    opacity: 0;
}
</style>

<!-- Custom scroll container to center on screen -->
<div style="position: absolute; top: 0; left: 0; bottom: 0; right: 0; overflow: scroll;" id="image-viewport">
    <!-- img sets size, svg fills it, overlaying links -->
    <div style="position: relative; margin: 0; width: fit-content; height: fit-content;">
        <img style="width: 22in; max-width: none" src="./media/mapth.webp">
        <svg viewBox="0 0 4096 3072" fill="none" xmlns="http://www.w3.org/2000/svg" style="position: absolute; top: 0; right: 0; bottom: 0; left: 0">
            <a ><rect opacity="0.5" x="211" y="390" width="391" height="231" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="602" y="159" width="391" height="231" fill="#CC2288"/></a>
            <a href="./topics/problem_pvnp.html"><rect opacity="0.5" x="755" y="885" width="391" height="335" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="476" y="2142" width="443" height="335" fill="#CC2288"/></a>
            <a href="./topics/type_theory_simple.html"><rect opacity="0.5" x="646" y="1458" width="347" height="181" fill="#CC2288"/></a>
            <a href="./topics/type_theory_dependent.html"><rect opacity="0.5" x="799" y="1785" width="347" height="253" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="1146" y="2099" width="433" height="253" fill="#CC2288"/></a>
            <a href="./topics/computation_fsm.html"><rect opacity="0.5" x="1297" y="2477" width="433" height="189" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="1615" y="2151" width="331" height="238" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="1663" y="1851" width="331" height="238" fill="#CC2288"/></a>
            <a href="./topics/logic_higher_order.html"><rect opacity="0.5" x="1182" y="1666" width="397" height="238" fill="#CC2288"/></a>
            <a href="./topics/logic_first_order.html"><rect opacity="0.5" x="1164" y="1220" width="397" height="238" fill="#CC2288"/></a>
            <a href="./topics/logic_zero_order.html"><rect opacity="0.5" x="1692" y="1269" width="397" height="211" fill="#CC2288"/></a>
            <a href="./topics/geometry_euclidean.html"><rect opacity="0.5" x="1692" y="766" width="397" height="238" fill="#CC2288"/></a>
            <a href="./topics/geometry_origami.html"><rect opacity="0.5" x="1582" y="528" width="397" height="238" fill="#CC2288"/></a>
            <a href="./topics/geometry_cartesian.html"><rect opacity="0.5" x="2648" y="603" width="379" height="182" fill="#CC2288"/></a>
            <a href="./topics/naive_set_theory.html"><rect opacity="0.5" x="2199" y="1220" width="337" height="238" fill="#CC2288"/></a>
            <a ><rect opacity="0.5" x="2129" y="1524" width="357" height="223" fill="#CC2288"/></a>
            <a href="./topics/arithmetic.html"><rect opacity="0.5" x="2837" y="1141" width="245" height="238" fill="#CC2288"/></a>
            <a href="./topics/route01.html"><rect opacity="0.5" x="2588" y="1196" width="245" height="96" fill="#CC2288"/></a>
            <a href="./topics/arithmetic_peano.html"><rect opacity="0.5" x="2890" y="1488" width="354" height="248" fill="#CC2288"/></a>
            <a href="./topics/arithmetic_presburger.html"><rect opacity="0.5" x="3107" y="1302" width="372" height="156" fill="#CC2288"/></a>
            <a href="./topics/type_theory_dimensions.html"><rect opacity="0.5" x="299" y="1760" width="430" height="181" fill="#CC2288"/></a>
        </svg>
    </div>
</div>

<script>
const viewport = document.getElementById('image-viewport');
const img = viewport.querySelectorAll('img')[0]

function centerViewport() {
    viewport.scrollTo(
        (img.width - viewport.clientWidth) / 2,
        (img.height - viewport.clientHeight) / 2,
    );
}

if (img.complete) centerViewport()
else img.addEventListener('load', centerViewport);
</script>

v6 | [It's Wargotime ▢](https://wargotime.com)