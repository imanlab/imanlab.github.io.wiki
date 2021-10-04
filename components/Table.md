This code can be used to insert a table in the page.

# Code

```html
<!--Publications-->
<section class="page-section alternate-bg">
    <div class="heading-container text-center">
        <h2 class="section-heading text-uppercase">Table example</h2>
        <h3 class="section-subheading text-muted">The table can be used for a simpler publication list.</h3>
    </div>
    <div class="container">
        <div class="table-responsive limit-vertical text-small">
            <table class="table table-striped">
                <thead>
                    <tr>
                        <th scope="col">Year</th>
                        <th scope="col">Authors</th>
                        <th scope="col">Title</th>
                        <th scope="col">Notes</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <th scope="row" colspan="4">2020</th>
                    </tr>
                    <tr>
                        <td></th>
                        <td>Tommaso Pardi, Valerio Ortenzi, Rustam Stolkin and A. Ghalamzan E.</td>
                        <td>Desired manipulability matching for path planning: trajectory constrained by Riemannian surface</td>
                        <td>Accepted for RA-L/ICRA publication 2020</td>
                    </tr>
                    <tr>
                        <td><a href="https://www.researchgate.net/publication/342660986_Estimating_An_Object's_Inertial_Parameters_By_Robotic_Pushing_A_Data-Driven_Approach" target="_blank" rel="noopener noreferrer">Link</a></th>
                        <td>Nikos Mavrakis, Amir Ghalamzan and Rustam Stolkin</td>
                        <td>Estimating An Object's Inertial Parameters By Robotic Pushing: A Data-Driven Approach</td>
                        <td>IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2020</td>
                    </tr>
                    <tr>
                        <th scope="row" colspan="4">2019</th>
                    </tr>
                    <tr>
                        <td><a href="https://ieeexplore.ieee.org/abstract/document/8968109?" target="_blank" rel="noopener noreferrer">Link</a></th>
                        <td>M. Selvaggio, A. Ghalamzan E., R. Moccia, F. Ficuciello and B. Siciliano</td>
                        <td>Needle grasping optimisation in minimally invasive robotic surgery using haptic shared control</td>
                        <td>IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2019</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</section>
```

# Output

[[/img/component-examples/table.png]]

# Customization

The basic structure of the table is as follows:

```html
<div class="table-responsive limit-vertical text-small">
    <table class="table table-striped">
        <thead>
            <tr>
                <th scope="col">Title column 1</th>
                <th scope="col">Title column 2</th>
                <th scope="col">Title column 3</th>
                <th scope="col">Title column 4</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Row 1, column 1.</td>
                <td>Row 1, column 2.</td>
                <td>Row 1, column 3.</td>
                <td>Row 1, column 4.</td>
            </tr>
            <tr>
                <td>Row 2, column 1.</td>
                <td>Row 2, column 2.</td>
                <td>Row 2, column 3.</td>
                <td>Row 2, column 4.</td>
            </tr>
            <tr>
                <td colspan="4">Row 3, columns 1 to 4</th>
            </tr>
            <tr>
                <th scope="row">Title row 4.</td>
                <td>Row 4, column 2.</td>
                <td>Row 4, column 3.</td>
                <td>Row 4, column 4.</td>
            </tr>
        </tbody>
    </table>
</div>
```

Class `limit-vertical` prevents the table from growing more than one page long. If the table is longer it will be limited in height and a scroll bar will appear to navigate it.

Class `text-small` reduces the font size. Use it if you want a more compact table.

Class `table-striped` colors one row every two, making the table more beautiful and easier to read.

```html
<thead>
    <tr>
        <th scope="col">Title column 1</th>
        <th scope="col">Title column 2</th>
        <th scope="col">Title column 3</th>
        <th scope="col">Title column 4</th>
    </tr>
</thead>
```

The `<thead></thead>` element defines the first row of the table with the titles of the columns.

```html
<tr>
    <td>Row 1, column 1.</td>
    <td>Row 1, column 2.</td>
    <td>Row 1, column 3.</td>
    <td>Row 1, column 4.</td>
</tr>
```

Normal rows are defined as a list of cells.

```html
<tr>
    <td colspan="4">Row 3, columns 1 to 4</th>
</tr>
```

One cell can span more than one column thank to the `colspan` attribute.

```html
<tr>
    <th scope="row">Title row 4.</td>
    <td>Row 4, column 2.</td>
    <td>Row 4, column 3.</td>
    <td>Row 4, column 4.</td>
</tr>
```

Rows can have titles as well.