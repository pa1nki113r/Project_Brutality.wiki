<!-- Editors Note [D3X]:--READ ME BEFORE EDITING: https://github.com/D3X1KAXYZ/Project_Brutality/wiki/_PB3.0-Wiki-Editing-Readme
-->

<h1> Frequently Asked Questions </h1>

<h3>Ports</h3>
<details open><summary>Show/Hide</summary>

<h5><u>What port do I use to PB3.0?</u></h5>
<table>
  <thead>
	<th>Source<br>Port</th>
	<th>Minimum<br>Version</th>
	<th>Notes</th>
  </thead>
  <tbody>
	<tr>
		<td><b>GZDooM</b></td>
		<td><b>4.5.0</b></td>
		<td><b>Use the latest version for guaranteed compatibility</b></td>
	</tr>
	<tr>
		<td>LZDooM</td>
		<td>3.88a</td>
		<td>May be discontinued at anytime. Compatibility is not guaranteed.</td>
	</tr>
	<tr>
		<td>Zandronum</td>
		<td><b>Not supported</b></td>
		<td><li>Zandronum does not support ZScript.</li> <blockquote> There are no Official versions of PB3.0 for Zandronum, nor are there plans to make one.<br>Any Zandronum pb3.0 builds are fan made and have no affiliation to the project.<br>We are not responsible for any bugs or the development of said mods</blockquote></td>
	</tr>
  </tbody>
</table>
<dl>
	<dt><h4><u>How do I play on IOS?</u></h4></dt>
	<dd><blockquote> Sadly, there currently is no known PB compatible GZDooM port for IOS</blockquote></dd>
	<dt><h4><u>How do I play on Android?</u></h4></dt>
	<dd><blockquote>You can play using <a title="Buy it here" href="https://play.google.com/store/apps/details?id=com.opentouchgaming.deltatouch&hl=en_US&gl=US">Delta Touch</a>.<Sup><b>Note:</b> We are not sponsored by or affiliated with Delta Touch or Open Touch Gaming.</Sup><br>There are currently no other PB compatible Gzdoom ports for android at the time of of writing this.</blockquote></dd>
	<dt><h4><u>Is it ok if I port it over to Zandronum?</u></h4></dt>
	<dd><blockquote>You are welcome to try, though do be respectful of our work and use proper modding etiquette.</blockquote></dd>
	<dt><h4><u>LZDooM and/or GZDooM keep giving me an error saying "OpenGL not accelerated!"</u></h4></dt>
	<dd><blockquote>This is a known issue with GZDooM (and LZDooM) and Intel integrated graphics drivers. Not entirely sure as to why, but that is not really important.<br/> Just download <a href="https://github.com/alexey-lysiuk/tools/raw/master/wtfi/Release/wtfi.exe">WTFI</a> and place it in the same folder as your source port executable.<br/>Drag and drop your source port's executable file onto wtfi.exe and let it do its thing.
<br/>Once its done, you should be able to run gzdoom or lzdoom normally.</blockquote></dd>
</dl>
</details>

<h3>Loaders and Add-ons</h3>
<details open><summary>Show/Hide</summary>

<dl>
	<dt><h4><u>What is a loader?</u></h4></dt>
	<blockquote><dd>A front end mod Loader/launcher is program that makes it easy to configure your source port of choice to run mods and add-ons</dd></blockquote>
	<dt><h4><u>Do I really need this? Drag and drop works just fine for me.</u></h4></dt>
	<blockquote><dd>We highly recommend one, as some mods and add-ons do not load properly. It also makes debugging issues and swapping mods in and out so much easier.</dd></blockquote>
	<dt><H4><u>I am looking for a loader. Any recommendations?</u></H4></dt>
</dl>
<h5>
Developer Recommendations
</h5>
<sup><em><b>The following tables of loaders are based on personal experiences, not cold hard facts. Some info may not be entirely accurate.</b></em></sup>
<details><summary>Mobile Key</summary><table>
<th rowspan=2>key</th><td>W</td><td>L</td><td>M</td><td>✅</td><td>⚠️</td><td>❌</td><td>❕</td><td>❓</td>
<tr><td>Windows</td><td>Linux</td><td>Mac</td><td>Binary<br/>Available</td><td>Can be compiled for</td><td>not supported</td><td>some self assembly required</td><td>Unknown</td></tr>
</table></details>

<table>
	<thead>
		<tr>
			<th>Loader</th>
			<th>Pros</th>
			<th>Cons</th>
			<th>Notes</th>
		</tr>
	</thead>
	<tbody>
		<tr><td colspan="8"></td></tr>
		<tr rowspan="3">
			<td rowspan="3"><abbr title="ZDoom launcher"><h6>ZDL</h6></abbr><br/><sup>zdoom launcher</sup><br/><br/>Releases:<BR/><a Href="https://github.com/lcferrum/qzdl/releases" title="release date: May 2, 2019&#10;Latest activity: May 22, 2019 (inactive)">3-1.1</a><BR/><a href="https://github.com/qbasicer/qzdl/releases/tag/v3.2.2.2-stable" title="original qzdl&#10;release date: Oct 26, 2013&#10;Latest activity: Oct 5, 2021 (slow)">3.2.2.2</a></td>
		</tr>
		<tr>
			<td colspan="3" align="center"><details><summary>Platforms:</summary>
				<table>
					<th>lcferrum 3-1.1</th>
					<th><abbr title="Windows">Windows</abbr></th>
						<td><abbr title="Executable Available">✅</abbr></td>
					<th><abbr Title="Linux">Linux</abbr></th>
						<td><abbr title="binary Available">✅</abbr></td>
					<th><abbr title="Mac OS">Mac OS</abbr></th>
						<td><abbr title="can be compiled for">⚠️</abbr></td>
					<tr>
					<th>qbasicer 3.2.2.2</th>
					<th><abbr title="Windows">Windows</abbr></th>
						<td><abbr title="Executable Available">✅</abbr></td>
					<th><abbr Title="Linux">Linux</abbr></th>
						<td><abbr title="can be compiled for">⚠️</abbr></td>
					<th><abbr title="Mac OS">Mac OS</abbr></th>
						<td><abbr title="can be compiled for">⚠️</abbr></td>
					</tr>
				</table>
				</details>
			</td>
		</tr>
		<tr>
			<td><li>A popular launcher</li><li>Simple and Flexible</li></td>
			<td><li>Configs dont always work</li><li>Development is stale</li><li>No built-in library function</li></td>
			<td>
				<li>There are several different forks, making finding the latest version confusing.</li>
				<li>Version 3.2.2.2 is the last qbasicer build to include binaries.<br/>Newer versions do exist but they require users to compile it themselves into a binary.</li>
			</td>
		</tr>
	<!--/tbody-->
<!--/table-->
<!--divider-->
<!--table-->
	<!--tbody-->
		<tr><td colspan="8"></td></tr>
		<tr>
			<td rowspan="4"><h6><a href="https://github.com/Youda008/DoomRunner/releases">DoomRunner</a></h6></td>
		</tr>
		<tr>
			<td colspan="3" align="center"><details><summary>Platforms:</summary>
				<table>
					<th>other</th>
						<td><a href="https://aur.archlinux.org/packages/doomrunner" title="Download via Package Manager">Arch-linux</a></td>
					<th><abbr title="Windows">Windows</abbr></th>
						<td><abbr title="Executable Available x32 and x64">✅</abbr></td>
					<th><abbr Title="Linux">Linux</abbr></th>
						<td><abbr title="binary Available">✅</abbr></td>
					<th><abbr title="Mac OS">Mac OS</abbr></th>
						<td><abbr title="not compatible">❌</abbr></td>
				</table>
				</details>
			</td>
		</tr>
		<tr>
			<td rowspan="1">
				<ul>
					<li>Flexible</li>
					<li>Infinite preset list</li>
					<li>Highly configurable DMFLAGS and multiplayer settings</li>
				</ul>
			</td>
			<td rowspan="1">
				<ul>
					<li>No built-in mod library function</li>
				</ul>
			</td>
			<td rowspan="1">
			<ul>
				<li>Similar feature set and design to zde</li>
					<ul>
						<li>Does not have a built in console output logger</li>
					</ul>
					<li>Development seems to be slow but active</li>
				</ul>
			</td>
		</tr>
	<!--/tbody>
</table>
				
<table>
	<tbody-->
		<tr>
		<tr></tr>
		<tr><td colspan="8"></td></tr>
		<tr>
			<td rowspan="3"><H6><a href="/FreaKzero/ssgl-doom-launcher/releases/tag/v2.0.0-devpreview.24"><abbr title="Super Shotgun Launcher">SSGL</abbr></a></H6><br/><sub>super shotgun launcher</sub></td>
		</tr>
		<tr>
			<td colspan="3" align="center"><details><summary>Platforms:</summary>
				<table>
					<th>Windows</th>
						<td><abbr title="Executable Available">✅</abbr></td>
					<th>Linux</th>
						<td><abbr title="binary Available">✅</abbr></td>
					<th>Mac OS</th>
						<td><abbr title="binary Available">✅</abbr></td>
				</table>
				</details>
			</td>
		</tr>
		<tr>
			<td><li>Modern design<li>GUI Themes</li><li>Perfect for beginners</li><li>Good for casual players</li><li>Multi-platform (Windows, Mac, Linux)</li></td>
			<td><li>Development is slow</li><li>Not so great for veterans</li><li>Not as flexible as the above</li></td>
			<td><li>Works best with simple directory layouts</li><li>May be a bit confusing for anyone familiar with other loaders</li><li>Loading directories and files with unrecognized extensions require command-line</li></td>
		</tr>
	<!--/tbody>
</table>

<table>
	<tbody-->
		<tr><td colspan="8"></td></tr>
		<tr>
			<td rowspan="3"><H6><a href="https://nephrite.uk/arachnotron">Arachnatron<br/>Launcher</a></H6></td>
		</tr>
		<tr>
			<td colspan="3" align="center"><details><summary>Platforms:</summary>
				<table>
					<th>Windows</th>
						<td><abbr title="Executable Available">✅</abbr></td>
					<th>Linux</th>
						<td><abbr title="can be compiled for">⚠️</abbr></td>
					<th>Mac OS</th>
						<td><abbr title="not supported">❌</abbr></td>
				</table>
				</details>
			</td>
		</tr>
		<tr>
			<td><li>Modern design<li>Custom GUI</li><li>Flexible</li><li>Infinite preset list</li><li>Highly configurable DMFLAGS and multiplayer settings</li></td>
			<td><li>Development is Static</li><li>might be overwhelming for casuals or newcomers</li></td>
			<td><li>ZDL levels of flexibility</li><li>May be a bit confusing for anyone familiar with other loaders</li><li>Profile setup is extensive and maybe a bit overwhelming, not for the impatient.</li></td>
		</tr>
	<!--/tbody>
</table>

<table>
	<tbody-->
		<tr><td colspan="8"></td></tr>
		<tr>
			<td rowspan="4"><H6><a href="https://www.doomlauncher.com/">Hakros<br/>Doom<br/>Launcher</a></H6></td>
		</tr>
		<tr>
			<td colspan="3" align="center"><details><summary>Platforms:</summary>
				<table>
					<th>Windows</th>
						<td><abbr title="Executable Available">✅</abbr></td>
					<th>Linux</th>
						<td><abbr title="not supported">❌</abbr></td>
					<th>Mac OS</th>
						<td><abbr title="not supported">❌</abbr></td>
				</table>
				</details>
			</td>
		</tr>
		<tr>
			<td><li>Modern design<li>Custom GUI</li><li>comes with ports, freedoom, and map generators </li><li>Infinite preset list</li><li>has a built in mod downloader</li></td>
			<td><li>Development is unknown</li><ul>
			<li>Not open source as far as I can tell</li>
			</ul><li>no directory support</li></td>
			<td><li>This thing is more of a platform than a launcher.</li><li>Perfect for those who a just starting out.</li><li>Flexibility is a mixed bag.</li><li>there is just way too much to talk about that there is no way i can cover it all here.</li></td>
		</tr>
		<tr><td colspan="3"><b>(NOTE: The version of PB3.0 available on hakros is old.)</b></td></td>
	</tbody>
</table>
Other launchers
<table>
	<thead>
		<tr>
			<th>Loader</th>
			<th>Platforms</th>
			<th>Pros</th>
			<th>Cons</th>
			<th>Notes</th>
		</tr>
	<tbody>
		<tr>
		<td><a Href="https://p36software.net/downloads/download_page?id=DML2"><abbr title="Doom mod loader">DML</abbr></a></td>
		<td><dl>
		<dt>Stable</dt>
		<dd>Windows (.exe)</dd>
		<dd>linux (requires Mono)</dd>
		<dd>Mac OS (requires Mono)</dd>
		<dt>Beta</dt>
		<dd>Windows (.exe)</dd>
		</dl></td>
			<td><li>Flexible</li><li>Library allows multiple paths</li><li>Port video and rendering settings</li></td>
			<td><li>UI is window heavy</li><li>Has issues with UI refresh/updates</li></td>
			<td><li>Might be a bit overwhelming at first</li><li>UI text and elements are not uniform</li><li>Loading directories and files with unrecognized extensions require command-line</li>
			<li>Linux and Mac OS requires extra setup.</li></td>
		</tr>
		<tr>
		<td><a Href="https://sourceforge.net/projects/zdexe/files/"><abbr title="ZDoom executor">ZDE</abbr></a></td>
			<td><dl>
			<dt>Stable</dt>
			<dd>Windows (.exe)</dd>
			<dt>Dev build (source)</dt>
			<dd>most platforms</dd>
			</dl></td>
			<td><li>Multiplayer and video configuration settings</li><li>Flexible</li><li>Helpful for debugging</li><li>10 quick profile buttons</li></td>
			<td><li>Development is active, but slow</li><li>Only 1 pwad directory configurable in library</li></td>
			<td><ul><li>Similar feature set to Doom Runner</li>
			<ul>
				<li>Would only recommend ZDE over Doom Runner if you are a developer</li>
				<li>The ability to pipe zdoom output to ZDE's console is handy for debugging</li>
			</ul>
			<li>Using Ipk3s and other unconventional IWAD files requires deselecting <code>Options->Check for IWAD</code></li>
			<li>released for windows, however can be built for other platforms</li>
			</ul>
			</td>
		</tr>
		<tr><td><a Href="https://gitlab.com/sdcofer70/enyo-launcher/-/releases">Enyo launcher</a></td><td>Windows<br/>Linux (may need to be compiled for)</td><td><li>Simple and flexible<sup>✳️</sup></li><li>quick and easy setup</li><li></li></td><td><li><sup>✳️</sup>Does not support directories</li><li>No DMFLAGS and multiplayer settings</li></td><td><li>I would only recommend this if you only want a basic zdl alternative.</li><li>Development is dead, with only bugfixes and minor things.</li><li><sub>✳️</sub>You can still load directories via commandline but all other files that come after must also be added via commandline</li><li>Console output requires <code>-stdout</code> to be added to the commandline options box</li></td></tr>
	</tbody>
</table>

<dl>
	<dt><u><h4>My add-ons won't load properly. I keep getting errors.</h4></u></dt>
	<dd><ol>
		<b><li>Make sure your load order is correct</li></b>
		<ol>
			<u><li>Maps</li></u>
			<blockquote><dd>Maps come first in order for Project Brutality or any mods to override the necessary files to make it compatible.</dd></blockquote>
			<u><li>Music Mods</li></u>
			<blockquote><dd>Music mods come after maps so they can override any music that the map may have.</dd></blockquote>
			<u><li>Main Mods</li></u>
			<blockquote><dd>Project Brutality and other mods sit here so they can override the map files but don’t override addon files.</dd></blockquote>
			<u><li>Mod Addons</li></u>
			<blockquote><dd>Supported addons/mods come after your main mod so they don’t get overwritten and cause errors.</dd></blockquote>
			<u><li>HUDs</li></u>
			<blockquote><dd>Heads Up Display addons (HUDs) come last in order to get all the necessary items and mechanics integrated into the HUD.</dd></blockquote>
		</ol>
		<b><li>Check for any updates</li></b>
		<b><li>Check your addons for compatibility issues</li></b>
			<blockquote><ul>
			<li>Add-ons of the same type may cause issues</li>
			<li>Some addons may have their own load order requirements. You should consult any posts or documentation included with add-ons</li>
			<li>Look through the console output for red error messages. Yellow messages can just be ignored as they are warnings, not errors.</li>
			<li>If all else fails, remove/deselect all add-ons and start re-adding the add-ons one by one</li>
			</ul></blockquote>
	</ol>
	</dd>
	<dt><u><h4>Where can I find or share my add-ons for PB3.0?</h4></u></dt>
	<blockquote><dd>
		<li><a href="https://discord.gg/2hJxXPc">Project Brutality Public Discord Server</a></li>
		<li><a Href="https://brutalrepository.pl/">The Brutal Repository</a></li>
		<!--<li><a href="https://www.moddb.com/mods/project-brutality">Moddb page</a></li>-->
		<li><a href="https://projectbrutality.com/">Project Brutality website</a></li>
	</dd></blockquote>
</dl>
</details>

<H3>Project Brutality</H3>
<details open><summary>Show/Hide</summary>
<dl>
	<dt><u><h4>When will PB 3.0 be released?</h4></u></dt>
	<blockquote><dd>When its done. We do not have a date or an estimate. It could come out tomorrow, it could come out in 10 years, or it could never come out. It would be nice if we could see the future, but we cannot. We have a lot of work to do, so please be patient. If you need your PB fix, play PB 2.03 or <a href="https://github.com/pa1nki113r/Project_Brutality/archive/refs/heads/master.zip"> download the 3.0 dev build.</a></dd></blockquote>
	<dt><u><h4>Why is it taking so long? BD came out years ago. Why don't my BD and old PB add-ons work with the latest dev build?</h4></u></dt><br>
	<blockquote><dd>Over the years, PB has evolved from a mere addon to a extended version of brutal doom. With 3.0, however, We are breaking away from BD entirely and completely overhauling the mod. Once the mod is finished, it will have a New gore system (powered by nashgore), new  monsters and AI, New weapons and sprites, etc. Currently, we are in the middle of the weapon overhaul, and have started overhauling some monster code. There is still a lot more to do, and nothing is exactly set in stone, so keep this in mind while playing.
</dd></blockquote>
<dt><h4>I don't like <code>insert New feature/sprite/etc here</code>. Why did you remove <code>insert old feature/sprite set/etc here</code>? Please bring <code>insert old feature/sprite set/etc here</code> back.</h4></dt>
<blockquote>
<dd>We know. Change sucks. We have waved goodbye to many weapons and features that we hold near to us as well. Whether its the old hmg or the carbine, we have been there and we hear you, however, everything that has been changed or removed was done so with for a reason.<br/>It could have been an asset from brutal doom, some old code that was way too janky to work with, or an old sprite set that just didn't fit in with the new sprites. In the case of  the old weapon sprite, a lot of work has gone into the new ones, and we hope you'll give them a chance. As for removed features, some of them may come back in the future once weapons and monsters are done. You are welcome to join the discord and suggest things, but please read the <a href="https://docs.google.com/document/d/1xuv9Qr89BiOgjPpjf96KBoOh-eoUaw9CGc58w88CWLg/edit"><b>guidelines</b></a> and be respectful.</dd>
</blockquote>
<dt><h4><u>The weapon animations look so blurry. How do I disable motion blur on the sprites? Can you remove the blur from the sprites? Why are you using motion blur? Too lazy to make or render out a few frames?</u></h4></dt>
<dt><h6>tl:dr; No, its not laziness. It is an artistic choice.</h6></dt>
<blockquote>
<dd>No, you are not going blind. Yes, the motion blur is baked into the animations. No, we don't plan to change it, as the decision to use motion blur is an intentional artistic decision, not one of laziness. It also has practical benefits as well. PB is already a fairly large mod without the extra frames and many have argued that some of the animations are too long. So even if it wasn't an artistic decision, it is one that makes sense from a practicality standpoint.<br/>If you'd like a full explanation as to why this decision was made, our resident animation and fx dev, Galdoc, has a video, <a href="https://www.youtube.com/watch?v=_Vog4ymkAfo">The Controversy: Anti-Aliasing and Motion Blur</a>, in which he explains his reasoning behind said decision.</dd>
</blockquote>
<dt><h4><u>The main menu is messed up. The logo and menu are overlapping.</u></h4></dt>
<blockquote><dd>You need to Enable Clean menu scaling in GZDooM by turning the following setting off:<br><code>Full Options Menu → Miscellaneous Options → Disable Clean Menu Scaling.</code></dd></blockquote>
<dt><h4><u>I am not getting any upgrades when I play. How can I get more upgrades? </u></h4></dt>
<blockquote><dd>We are aware that the spawning system is rather skewed and stingy. This is due to the overhaul. We will fix this at some point, though not sure when exactly. In the meantime, we recommend using the <code>Chaotic random</code> preset as the odds are way higher.</dd></blockquote>
<dt><h4><u>I can't play. Its too laggy. How can I reduce lag?</u></h4></dt>
<blockquote><dd>Lag. the bane of gamers the world over (<sub><sup>unless you are one of those players on COD running a lag switch XD</sup></sub>), and a thorn in our side as well. PB has been plagued with this for quite some time. Some of us have actually had to upgrade our hardware in order to allow us to work on the project, however, there maybe hope for you. Many people within the community have gone out in search of lost frames and have not come back empty handed.<br/>
If you are having performance issues with pb3.0, Try any of the following: 
<ul>
<li>Make sure your system is not burning up. May want to let it cooldown first.</li>
<li>Run pb from internal storage.</li>
<li>If you are using PBVP models, try turning on model culling.</li>
<li>adjust gore settings in pb.</li>
<li>Bind the clear gore and toggle pbvp keybinds in pb3.0. Be sure to clear gore if you start experiencing lag. you can also turn pbvp models on/off at anytime using the toggle keybind.</li>
<li>Turn off texture filtering and lighting effects in display options and remove texture mods</li>
<li>If you are using GZDooM, try changing the rendering api to opengles. If that doesn't work, try LZDooM.</li><BR/><B>Note: Do not mess with following unless you know what you are doing.</B>
<li>Close all unnecessary/background programs/processes</li>
<li>EXIT Discord and close all browsers. (They eat up resources even if runningin the background) </li>
<li>Set the source port process to run at a higher priority level.</li>
</ul><sup>Note: PB3.0 may strugle with large maps and maps with large enemy and actor counts.</sup><br/>If none of this has helped, don't lose hope. PB3.0 is still a work in progress and we are constantly working on improving the performance of the mod. Our hope is that with the switch to zscript, the mod will run so much better.</dd></blockquote>
<dt><h4><u>I can't download the mod as the file keeps getting corrupted. I downloaded the mod, but when I try to extract it, I get an error or just end up with a bunch of files and folders. Where is the mod? How do I build the pb3.0 pk3 file?</u></h4></dt>
<blockquote>
<dd>You can put the winrar, 7zip, and slade3 away, because the zip file is the mod itself. Just load it like you would any other mod. PK3s are just zip files with the only difference being the extension.<br/><sub>Side Note: If you have downloaded a file multiple times and your archive manager keeps giving you errors, try updating your archive managment software.</sub><br/><sup>NOTE: PB3.0 IS NOT AFFILIATED WITH OR SPONSORED BY WINRAR, 7ZIP, OR SLADE3.</sup><br/><h4><u>Where is the download button?</u></h4>
To download the latest build, scroll up to the top and click the green button labeled <strong>Code &#9662;</strong> then click <a href="https://github.com/pa1nki113r/Project_Brutality/archive/refs/heads/master.zip" title="You can also click here to download.">Download Zip</a>. If you are on mobile and don&#39;t see a button, you&#39;ll need to turn on desktop view. If you are on destop, maximize the window.<br/>
<sub>Fun Fact: On desktop, Github switches to mobile layout if your window size is less than 768px wide.</sub>
<h4><u>Do I have to change the extension? how do I change it to a pk3?</u></h4>Nope. GZDooM and LZDooM support zip files. The only reason you would need to change the extension is if you were either using some editting software or loader that didn't allow zip files.<br/><sub>PS. All you need to do to turn the zip file into a pk3 file is to change the extension.</sub><br/><H4>
<u>I tried running the mod as a zip/pk3 file and it won't load.</u>
</H4>If you have gone through your load order and made sure that everything is correct, Your download may actually be corrupted sadly. Try redownloading the mod. If that fails, hop over to our discord server, where you can find a mirror link.<br/>
<h4><u>... but, I am using Delta Touch. Its not recognizing the file.</u></h4>
Delta Touch now supports Zip files as well. Update your app and make sure you put the mod in the correct location.
</dd>
</blockquote>
<dt><h4><u>Where is the PB HUD? HUD is missing completely, I currently have the old doom bar hud, or my hud looks way different.</u></h4></dt>
<blockquote><dd>
<details><summary>image of PB 3.0 hud</summary><ul><img src="https://user-images.githubusercontent.com/18036439/161672725-ca84aa0a-482d-4fbf-9d5e-2cab82dbace6.png"/></ul></details>
In short, the PB hud requires the althud to be off and the screen size to be set to 11.<br/>
<u>Click one of the following that matches your problem</u>
<ul>
<details !open><summary><b>My hud looks way different.(althud is enabled)</b></summary>
<ul>
<img src="https://user-images.githubusercontent.com/18036439/161447053-a04355dd-d2e5-4214-b56f-5b98c1437a55.png" alt="althud"/>
If this is similar to what your hud looks like, then you have the alternative hud enabled. To fix this, you can either type <code>hud_althud 0</code> into the console or turn it of by going to <code>Options → HUD Options → Alternative HUD → Enable Alternative HUD : off</code>
<details><summary>Step by step in <b>GZDooM</b></summary>
<ul><img src="https://user-images.githubusercontent.com/18036439/161452410-8cd695d5-6477-4aa9-9b4f-dd91d4be6c02.png" alt="GZDooM Settings(hud)"/>
<img src="https://user-images.githubusercontent.com/18036439/161452474-6f1ccbb3-99b3-43b3-a450-78ea4b2bd3ea.png" alt="GZDooM HUD Settings(althud)"/>
<img src="https://user-images.githubusercontent.com/18036439/161452548-ed75a4f0-8536-4dd0-8e3c-78ff0993a14e.png" alt="GZDooM Alt hud settings(althud off)"/>
</ul></details>
<details><summary>Step by step in <b>LZDooM</b></summary>
<ul><img src="https://user-images.githubusercontent.com/18036439/161449893-31d2ae9d-64ea-46df-9537-6e32fafa6a5e.png" Alt="LZDooM Settings(hud)"/>
<img src="https://user-images.githubusercontent.com/18036439/161449907-8fc325ba-bc20-4cc4-8778-471e185af2e7.png" alt="LZDooM HUD Settings(althud)"/>
<img src="https://user-images.githubusercontent.com/18036439/161449918-59c3b633-253b-4fa0-9d58-3a258339e353.png" alt="LZDooM Alt hud settings(althud off)"/>
</ul></details></ul></details>
<details><summary><b>My hud is missing completely. (screen size over 11)</b><br/> or <b>I have the original doom hud. (screen size is under 11)</b></summary>
<ul><img src="https://user-images.githubusercontent.com/18036439/161670953-f0253731-ac2a-462f-8213-5723e59993d4.png" alt="original doom HUD"/> The image above shows the original doom hud (this version does have a couple extra display counters for inventory stuff, but thats not important nor relevant here). When screen size is set lower to 10, there will also be a border around the screen.<br/>
If you are missing your hud entirely, like the image below, you most likely have a screen size of 12.
<img src="https://user-images.githubusercontent.com/18036439/161452642-7f10e45c-31ca-4d6d-8bb8-42681305a602.png" Alt="hud is missing because screensize is 12"/>
in both cases though, your screen size is not set to 11 and both situations can be solved by either typing <code>screenblocks 11</code> into the console or setting the screen size 11 by going to <code>options → Display Options → Screen Size : 11</code>. Alternatively, you may be able to change the screen size by pressing the <code>-</code> key if you are missing the hud or <code>=</code> key if you the original doom hud. You may have to press the <code>=</code> key multiple times if you have a border in addition to the doom hud. this method may not work if you have changed these keybinds to something else or have a different keyboard layout (such as azerty or a non-english qwerty).
</ul>
<details><summary>Step by step in <b>GZDooM</b></summary>
<ul>
<img src="https://user-images.githubusercontent.com/18036439/161452334-47453635-f089-4163-ac90-4e6124a354db.png" alt="GZDooM Settings(display)"/>
<img src="https://user-images.githubusercontent.com/18036439/161452601-9e542de6-c83a-41bc-83d0-26b47f228f0a.png" alt="GZDooM Display Settings(screen size)"/>
</ul></details>
<details><summary>Step by step in <b>LZDooM</b></summary>
<ul>
<img src="https://user-images.githubusercontent.com/18036439/161450125-a2ca9ccb-26a2-4d2c-8840-9bb6f7bf6841.png" alt="LZDooM Settings(display)"/>
<img src="https://user-images.githubusercontent.com/18036439/161450201-a48ccab9-3f00-46f8-a227-c9c3a057f3ec.png" alt="LZDooM Display Settings(screen size)"/>
</ul></details>
</details></ul>
</dd></blockquote>
<dt><H4><u>I can't move! I have already tried reinstalling GZDooM but nothing works. If i blow myself up then the game crashes/errors out.</u></H4></dt>
<blockquote>
<dd><b><sub>TL;DR: Delete your gzdoom.ini and relaunch the game.</sub></b><br/><br/> We are aware of this. It's too rare and unpredictable to recreate and test ourselves, but common enough that we have an idea/theory of what might be happening and how to "fix" it. For whatever reason, the ini file sometimes gets corrupted or doesn't initialize/generate properly upon first time launch. Not everyone faces this issue, so its hard to know for sure what is truly happening. all we do know is that deleting the ini and relaunching gzdoom seems to fix this issue.<br/>You can find the gzdoom.ini file in the same folder that you have gzdoom installed.</dd>
</blockquote>

<!--editor note[D3X]: kamils compressed build-->
</dl>
</details>