If you want to translate strings in brick footer use this:

1. 
In your functions.php add this:

        wp_localize_script('gc_social_wall', 'gc_social_wall', array(
            'container'            => '#bricks .bricks-content',
            'container_buttons'    => '#bricks nav .bricks-buttons',
            'ajax_url'             => admin_url( 'admin-ajax.php' ),
            'width'                => (string) get_option('globals_brick_width'),
            'gutter'               => (string) get_option( 'globals_brick_gutter' ),
            'translation_posted' => __('posted', 'p46_theme'),
            'translation_ago' => __('ago', 'p46_theme'),
            'translation_year' => __('year', 'p46_theme'),
            'translation_month' => __('month', 'p46_theme'),
            'translation_day' => __('day', 'p46_theme'),
            'translation_hour' => __('hour', 'p46_theme'),
            'translation_minute' => __('minute', 'p46_theme'),
            'translation_second' => __('second', 'p46_theme'),
        ));

And replace p46_theme with your text domain.

2.
Replace the following functions:

	this.getFooter = function(link, from_name, time_ago){
		var footer = [];

		footer.push('<footer>');
		footer.push('<a href="' + link + '" target="_blank">');
		footer.push('<div class="brick-type">');
		footer.push('<i class="fa ' + this.options.icon + '"></i>');
		footer.push('</div>');
		footer.push('<div class="txt">');
		footer.push(from_name + '<br><small>'+gc_social_wall.translation_posted+' ' + time_ago + '</small>');
		footer.push('</div>');
		footer.push('</a>');
		footer.push('</footer>');
		return footer.join(' ');
	};

	this.getElapsedTime = function(time){
		var str   = '';
		var items = [];
		var date  = new Date();
		var d     = new Date();
		var time  = date.getTime() - time;
		var text  = '';
		var unit  = 0;
		var res   = {
			year   : 0,
			month  : 0,
			day    : 0,
			hour   : 0,
			minute : 0,
			second : 0
		};

		var tokens = {
			'31536000000' : gc_social_wall.translation_year,
			'2592000000'  : gc_social_wall.translation_month,
			'86400000'    : gc_social_wall.translation_day,
			'3600000'     : gc_social_wall.translation_hour,
			'60000'       : gc_social_wall.translation_minute,
			'1000'        : gc_social_wall.translation_second
		};

		for(var key in tokens)
		{
			text = tokens[key];
			unit = parseInt(key);
			if(time < unit) continue;

			res[text] = Math.floor(time/unit);
			time = time-(res[text]*unit);
		}
		for(var key in res)
		{
			if(!parseInt(res[key])) continue;
			items.push(res[key] + ' ' + key + ' ');
		}
		items = items.slice(0, 2);
		return items.join(' ') + ' '+gc_social_wall.translation_ago;
	}