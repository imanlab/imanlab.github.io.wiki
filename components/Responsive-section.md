This is a very basic, but very powerful section that uses the grid structure from Bootstrap to display the content in a responsive way (i.e. content adapts to different screen sizes).

# Code

```html
<!--Responsive-->
<section class="page-section alternate-bg">
    <div class="container">
        <div class="heading-container text-center">
            <h2 class="section-heading text-uppercase">Heading</h2>
            <h3 class="section-subheading text-muted">Subheading: lorem ipsum dolor sit amet consectetur.</h3>
        </div>
        <div class="row text-center">
            <div class="col-md-4">
                <h3>I don't know</h3>
                <p class="text-muted">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Minima maxime quam architecto quo inventore harum ex magni, dicta impedit.</p>
            </div>
            <div class="col-md-4">
                <h3>what to</h3>
                <p class="text-muted">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Minima maxime quam architecto quo inventore harum ex magni, dicta impedit.</p>
            </div>
            <div class="col-md-4">
                <h3>write here</h3>
                <p class="text-muted">Lorem ipsum dolor sit amet, consectetur adipisicing elit. Minima maxime quam architecto quo inventore harum ex magni, dicta impedit.</p>
            </div>
        </div>
    </div>
</section>
```

# Output

[[/img/component-examples/responsive.png]]

# Customization

This basic examples shows three columns that collapse to a single column for small screens.  
You can learn more about the Bootstrap grid [here](https://getbootstrap.com/docs/5.1/layout/grid/). It's quite vast and requires some good HTML and CSS skills, but can be really powerful. 

You  can obviously place any HTML content inside the columns.