We already have our module data entered via the WordPress admin panel. Now in order to fetch the data, you will need to call a function. Go to `index.php` file and use the following code - 

```php
$modules = w3r_get_modules('frontpage');
w3r_dd($modules);
```

It should print your entered data as an array - 

```text
Array
(
    [card] => stdClass Object
        (
            [module_id] => 1
            [header] => Card header
            [title] => Card title
            [subtitle] => Commodi veniam non perferendis
            [image] => https://picsum.photos/300/150?image=0
            [body] => Lorem ipsum dolor sit amet, consectetur adipisicing elit.
            [button_text] => Join now
            [date] => 27th Jan, 2018
            [footer] => Card footer
        )

    [box] => stdClass Object
        (
            [module_id] => 2
            [header] => Box header
            [body] => Box content
            [footer] => box footer
        )

)
```

You may even fetch only one module by using the following code - 

```php
$card_module = w3r_get_module('card', 'frontpage');
w3r_dd($card_module);
```

Response will look like 

```
stdClass Object
(
    [module_id] => 1
    [header] => Card header
    [title] => Card title
    [subtitle] => Commodi veniam non perferendis
    [image] => https://picsum.photos/300/150?image=0
    [body] => Lorem ipsum dolor sit amet, consectetur adipisicing elit.
    [button_text] => Join now
    [date] => 27th Jan, 2018
    [footer] => Card footer
)
```

You just need to use those data into the HTML. Let's do this and it should look like - 

```php
<?php
get_header();

$modules = w3r_get_modules('frontpage');
$card = $modules['card'];
$box = $modules['box'];
?>
    <div class="container">
        <div class="column">

            <div class="card">
                <div class="card-header">
                    <?= $card->header ?>
                </div>
                <div class="card-body">
                    <h5 class="card-title"><?= $card->title ?></h5>
                    <h6 class="card-subtitle"><?= $card->subtitle ?></h6>
                    <img class="card-body-img rounded" src="<?= $card->image ?>" alt="">
                    <p class="card-text"><?= $card->body ?></p>
                    <a href="#" class="button button-primary"><?= $card->button_text ?></a>
                    <p class="card-information"><?= $card->date ?></p>
                </div>
                <div class="card-footer">
                    <?= $card->footer ?>
                </div>
            </div>

            <div class="box box-secondary">
                <div class="box-header"><?= $box->header ?></div>
                <p class="box-body"><?= $box->body ?></p>
                <div class="box-footer"><?= $box->footer ?></div>
            </div>

        </div>
    </div>
<?php
get_footer();
```

Congratulations! You have successfully applied data into the template! 