<!doctype html>
<html class="no-js" lang="en">
	<head>
		<meta charset="utf-8">
		<meta http-equiv="x-ua-compatible" content="ie=edge">
		<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<meta name="author" content="{{ AUTHOR }}">
		<title>{% block title %}{{ SITENAME }}{% endblock %}</title>
    
	
		<!-- Style -->
		<link rel="stylesheet" href="css/app.css"> <!--#TODO changer le path -->


		<!--link rel="stylesheet" href="{{ SITEURL }}/theme/css/style.css"/-->
		<link rel="stylesheet" href="{{ SITEURL }}/theme/css/pygments.css"/>
		<link rel="stylesheet" href="{{ SITEURL }}/theme/css/foundation-icons.css"/>
		<link rel="stylesheet" href="{{ SITEURL }}/theme/css/lightbox.css"/>

		<!-- Syndication -->
  
		<link href="/{{ FEED_ALL_ATOM }}" type="application/atom+xml" rel="alternate" title="{{ SITENAME }} RSS Feed"/>

		<!-- Google analytics -->
		{% include 'includes/ga.html' %}

	</head>
  
	<body>
	<!--'body'content'here'-->
		<!-- Nav Bar -->
				
		<div class="top-bar">
			<div class="top-bar-left">
				<ul class="menu">
					<li class="menu-text">	
			<h1><a href="{{ SITEURL }}">Accueil</a></h1>
		</li>
		{% for page in PAGES %}
        <li><a href="{{ SITEURL }}/{{ page.url }}">{{ page.title }}</a></li>
        {% endfor %}
		</li>
    </ul>
  </div>
  <div class="top-bar-right">
    <ul class="menu">
             <li><a href="{{ SITEURL }}/archives.html"><i class="fi-list-thumbnails"></i> Archives</a></li>
        <li><a href="/{{ FEED_ALL_ATOM }}" type="application/atom+xml" rel="subscribe-rss"
             title="Subscribe via RSS"><i class="fi-rss"></i></a></li>
        <li class="has-form">  
          <form action="{{ SIMPLE_SEARCH }}" method="get">
            <div class="row collapse">
              <div class="large-9 small-10 columns" >
                <input type="search" name="q" results="0" placeholder="Search">
                <input type="hidden" name="q" value="site:{{ ABSURL }}" />
              </div>
            </div>    
          </form>
        </li>       
    </ul>
  </div>
</div>
		
		
		
		
		
		
		<div class="grid-container">




<body>

