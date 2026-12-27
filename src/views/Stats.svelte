<script>
    import { blur } from 'svelte/transition';
    import { data, openRecap } from '../app/store';
    import { generateAvatarURL, getGitHubContributors, hasDiscriminator } from '../app/helpers';
    import { fetchDMUsers } from '../app/extractor';
    import generateDemoData from '../app/demo';
    import Chart from 'svelte-frappe-charts';
    import Modal from '../components/Modal.svelte';
    import { getContext, onMount, onDestroy } from 'svelte';
    import { useTooltip } from '@untemps/svelte-use-tooltip';
    import { toast } from '@zerodevx/svelte-toast';
    import { navigate } from 'svelte-routing';

    import ProfileCard from '../components/ProfileCard.svelte';
    import Card from '../components/Card.svelte';
    import FunFact from '../components/FunFact.svelte';
    import Leaderboard from '../components/Leaderboard.svelte';
    import LeaderboardItem from '../components/LeaderboardItem.svelte';

    const demo = window.location.href.includes('/demo');

    onMount(() => {
        if (demo) {

            const demoData = generateDemoData();
            data.set(demoData);

        } else if ($data) {
            toast.push('Your data has been loaded!', {
                theme: {
                    '--toastBackground': '#48BB78',
                    '--toastProgressBackground': '#2F855A'
                }
            });

            if ($openRecap) {
                openRecap.set(false);
                openShareSheet();
            } else askForStar(STAR_ASK_AFTER);
        } else navigate('/');
    });

    onDestroy(() => clearTimeout(starTimer));

    const { open } = getContext('simple-modal');

    const showModal = (message) => {
        open(Modal, { message });
    };

    // Once per browser: a while into the stats, or right after the recap closes on a card shared. Never over
    // the recap, and never for the demo, whose stats aren't the visitor's.
    const STAR_ASK_KEY = 'star-asked';
    const STAR_ASK_AFTER = 30000;
    let starTimer;
    const starAsked = () => {
        try {
            return localStorage.getItem(STAR_ASK_KEY) !== null;
        } catch {
            return true;
        }
    };
    const askForStar = (delay) => {
        clearTimeout(starTimer);
        if (demo || starAsked()) return;
        starTimer = setTimeout(() => {
            if (ShareSheet || document.visibilityState !== 'visible' || starAsked()) return;
            try {
                localStorage.setItem(STAR_ASK_KEY, '1');
            } catch {
                // A full storage: the page may ask again on a later visit.
            }
            showModal('<div style="text-align: center">Like what you see?<br>⭐ <a href="https://github.com/Androz2091/discord-data-package-explorer" target="_blank" data-umami-event="github-star">Star DDPE on GitHub</a>, it helps others find it.<br>And say hello in <a href="https://androz2091.fr/discord" target="_blank">our Discord server</a>!</div>');
        }, delay);
    };

    // Inside the target, as svelte-tooltip's tip was, so it keeps the text's font and color.
    const tooltip = (content) => ({ content, position: 'bottom', offset: 8, portal: false });

    // Three names at most, like the avatars: a list is as wide as its longest name, and on a phone that widens
    // the page.
    const groupName = (members) => members.length ? `${members.slice(0, 3).map((member) => member.username).join(', ')}${members.length > 3 ? ` and ${members.length - 3} more` : ''}` : 'Unknown group';

    let shownDMs = 10;
    let shownChannels = 10;
    let shownGuilds = 10;
    let fetchingDMs = false;
    const showMoreDMs = async () => {
        if (fetchingDMs) return;
        fetchingDMs = true;
        // Setting the store again would redraw the charts, so the users looked up aren't stored.
        await fetchDMUsers($data.topDMs.slice(shownDMs, shownDMs + 10).filter((dm) => !(dm.isGroupDM ? dm.members : dm.userData)));
        shownDMs += 10;
        fetchingDMs = false;
    };

    const perDay = (value) => `${value >= 10 ? Math.round(value).toLocaleString('en-US') : value.toLocaleString('en-US', { maximumSignificantDigits: 2 })} per day`;

    const hoursLabels = new Array(24).fill(0).map((v, i) => i == 0 ? '12am' : i < 12 ? `${i}am` : i == 12 ? '12pm' : `${i-12}pm`);

    // The share sheet, its cards and what draws them load when someone is about to open it.
    const loadShareSheet = () => import('../components/share/ShareSheet.svelte');
    const preloadShareSheet = () => loadShareSheet().catch(() => {});
    let ShareSheet = null;
    let shareButton;
    let shared = false;
    const openShareSheet = () => loadShareSheet().then((module) => {
        clearTimeout(starTimer);
        ShareSheet = module.default;
    }, () => toast.push('The share cards couldn\'t load. Check your connection and try again.'));
    const closeShareSheet = () => {
        ShareSheet = null;
        shareButton.focus();
        askForStar(shared ? 1000 : STAR_ASK_AFTER);
        shared = false;
    };
    </script>

    <div class="statistics" transition:blur>
        {#if $data}
            <div class="cards">
                <Card name="profile">
                    <ProfileCard
                        name="{ $data.user.username }"
                        discriminator="{ hasDiscriminator($data.user.discriminator) ? $data.user.discriminator.toString().padStart(4, '0') : null }"
                        avatar="{ generateAvatarURL($data.user.avatar_hash, $data.user.id, $data.user.discriminator) }"
                    />
                    <button class="share" bind:this={shareButton} on:click={openShareSheet} on:pointerenter={preloadShareSheet} on:focus={preloadShareSheet}>
                        <svg fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8.684 13.342C8.886 12.938 9 12.482 9 12c0-.482-.114-.938-.316-1.342m0 2.684a3 3 0 110-2.684m0 2.684l6.632 3.316m-6.632-6l6.632-3.316m0 0a3 3 0 105.367-2.684 3 3 0 00-5.367 2.684zm0 9.316a3 3 0 105.368 2.684 3 3 0 00-5.368-2.684z"></path></svg>
                        Share your recap
                    </button>
                </Card>
                <Card name="first">
                    <FunFact
                        svg="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"
                        content="You talked to % distinct users"
                        count="{ $data.dmChannelCount }"
                        explanation="Well, you know a lot of people!"
                    />
                    <FunFact
                        svg="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"
                        content="You sent % messages on Discord"
                        count="{ $data.sentMessageCount }"
                        explanation="That's about { $data.averageMessageCountPerDay && $data.averageMessageCountPerDay.toLocaleString('en-US') } messages per day!"
                    />
                    <FunFact
                        svg="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"
                        content="You opened Discord % times"
                        count="{ $data.openCount }"
                        explanation="You are opening Discord ~{ $data.averageOpenCountPerDay && $data.averageOpenCountPerDay.toLocaleString('en-US') } times per day!"
                    />
                </Card>
                <Card name="second">
                    <FunFact
                        svg="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0za9 9 0 11-18 0 9 9 0 0118 0z"
                    >
                        <div  slot="content">
                        <h3>
                            You spent
                            <span class="text-discord" on:click="{ $data.payments.list.length ? showModal(`<h3 style="text-align: center">${$data.payments.list}</h3>`) : undefined }">
                                { $data.payments.total }
                            </span>
                            on Discord
                        </h3>
                        </div>
                    </FunFact>
                    <FunFact
                        svg="M16 12a4 4 0 10-8 0 4 4 0 008 0zm0 0v1.5a2.5 2.5 0 005 0V12a9 9 0 10-9 9m4.5-1.206a8.959 8.959 0 01-4.5 1.207"
                        content="You sent % characters through Discord"
                        count="{ $data.characterCount }"
                    />
                    <FunFact svg="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z">
                        <h3 slot="content">Your favorite words are
                            <span class="text-discord" use:useTooltip={tooltip(`Used ${$data.favoriteWords[0].count.toLocaleString('en-US')} times`)}>{$data.favoriteWords[0].word}</span> and
                            <span class="text-discord" use:useTooltip={tooltip(`Used ${$data.favoriteWords[1].count.toLocaleString('en-US')} times`)}>{$data.favoriteWords[1].word}</span>
                        </h3>
                    </FunFact>
                    <FunFact
                        svg="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"
                        content="You clicked on % Discord notifications"
                        count="{ $data.notificationCount }"
                        explanation="If I were you I would set my status to DND right now..."
                    />
                </Card>
                <Card name="hours">
                    <h1>Your Discord Hours</h1>
                    <p>{ hoursLabels[$data.hoursValues.indexOf(Math.max(...$data.hoursValues))] } is definitely your favorite hour to chat with your friends!</p>
                    <Chart data={{
                        labels: hoursLabels,
                        datasets: [
                            {
                                name: 'Messages',
                                values: $data.hoursValues
                            }
                        ]
                    }} axisOptions="{{
                        xAxisMode: 'tick'
                    }}" type="bar" />
                    <small>Messages count in the time zone they were sent from, or in yours when Discord didn't record it.</small>
                </Card>
                <Card name="third">
                    <FunFact
                        svg="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"
                        content="You joined % voice channels"
                        count="{ $data.joinVoiceChannelCount }"
                    />
                    <FunFact
                        svg="M21 3l-6 6m0 0V4m0 5h5M5 3a2 2 0 00-2 2v1c0 8.284 6.716 15 15 15h1a2 2 0 002-2v-3.28a1 1 0 00-.684-.948l-4.493-1.498a1 1 0 00-1.21.502l-1.13 2.257a11.042 11.042 0 01-5.516-5.517l2.257-1.128a1 1 0 00.502-1.21L9.228 3.683A1 1 0 008.279 3H5z"
                        content="You accepted % calls in DMs"
                        count="{ $data.joinCallCount }"
                    />
                    <FunFact
                        svg="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"
                        content="You added % reactions on messages"
                        count="{ $data.addReactionCount }"
                    />
                    <FunFact
                        svg="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"
                        content="You edited % of your messages"
                        count="{ $data.messageEditedCount }"
                    />
                    <FunFact
                        svg="M11 4a2 2 0 114 0v1a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-1a2 2 0 100 4h1a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-1a2 2 0 10-4 0v1a1 1 0 01-1 1H7a1 1 0 01-1-1v-3a1 1 0 00-1-1H4a2 2 0 110-4h1a1 1 0 001-1V7a1 1 0 011-1h3a1 1 0 001-1V4z"
                        content="You used % Slash Commands"
                        count="{ $data.slashCommandUsedCount }"
                    />
                    <FunFact
                        svg="M5.88657 21C5.57547 21 5.3399 20.7189 5.39427 20.4126L6.00001 17H2.59511C2.28449 17 2.04905 16.7198 2.10259 16.4138L2.27759 15.4138C2.31946 15.1746 2.52722 15 2.77011 15H6.35001L7.41001 9H4.00511C3.69449 9 3.45905 8.71977 3.51259 8.41381L3.68759 7.41381C3.72946 7.17456 3.93722 7 4.18011 7H7.76001L8.39677 3.41262C8.43914 3.17391 8.64664 3 8.88907 3H9.87344C10.1845 3 10.4201 3.28107 10.3657 3.58738L9.76001 7H15.76L16.3968 3.41262C16.4391 3.17391 16.6466 3 16.8891 3H17.8734C18.1845 3 18.4201 3.28107 18.3657 3.58738L17.76 7H21.1649C21.4755 7 21.711 7.28023 21.6574 7.58619L21.4824 8.58619C21.4406 8.82544 21.2328 9 20.9899 9H17.41L16.35 15H19.7549C20.0655 15 20.301 15.2802 20.2474 15.5862L20.0724 16.5862C20.0306 16.8254 19.8228 17 19.5799 17H16L15.3632 20.5874C15.3209 20.8261 15.1134 21 14.8709 21H13.8866C13.5755 21 13.3399 20.7189 13.3943 20.4126L14 17H8.00001L7.36325 20.5874C7.32088 20.8261 7.11337 21 6.87094 21H5.88657ZM9.41045 9L8.35045 15H14.3504L15.4104 9H9.41045Z"
                        strokeWidth={1}
                        strokeLinecap="square"
                        strokeLinejoin="square"
                        content="You have spoken in % different text channels"
                        count="{ $data.channelCount }"
                        explanation="{ $data.guildCount > 0 ? `That's ~${Math.round($data.channelCount / $data.guildCount)} per guild!` : '' }"
                    />
                </Card>
                <!-- The visitor has their package at hand, so the link goes straight to where Dumpus opens one. -->
                {#if !demo}
                    <Card name="dumpus">
                        <div class="dumpus">
                            <div>
                                <h1>There's more in your package</h1>
                                <p>Dumpus is DDPE's successor, free and by the same author. Open the same <code>package.zip</code> in it to see:</p>
                                <ul>
                                    <li>your last 4 weeks, 6 months or year, not only the total</li>
                                    <li>a page for each friend, group and server</li>
                                    <li>who you call the most</li>
                                </ul>
                                <a class="dumpus-open" href="https://web.dumpus.app/onboarding/access/file/" target="_blank" data-umami-event="dumpus-stats">Open my package in Dumpus</a>
                                <p class="note">In your browser, or in the app for <a href="https://dumpus.app" target="_blank" data-umami-event="dumpus-stats-app">iOS and Android</a>.</p>
                            </div>
                            <img src="/dumpus.webp" alt="Two pages of Dumpus: your stats at a glance, and a friend's page" width="500" height="330" loading="lazy">
                        </div>
                    </Card>
                {/if}
                <Card name="top-users">
                    <Leaderboard title="Top Users" description="The users you chat the most with!" more={$data.topDMs.length > shownDMs ? showMoreDMs : null}>
                        {#if $data.lookupsFailed}
                            <p class="hint">Names and avatars couldn't be loaded. If an ad blocker is on, allow {import.meta.env.VITE_DISWHO_URL.replace(/^https?:\/\//, '')} and load your package again.</p>
                        {/if}
                        {#each $data.topDMs.slice(0, shownDMs) as channel, i}
                            {#if channel.isGroupDM}
                                <LeaderboardItem
                                    position={i}
                                    avatarURLs={channel.members.length ? channel.members.map((member) => generateAvatarURL(member.avatar, member.id, member.discriminator)) : [generateAvatarURL()]}
                                    name={channel.name || groupName(channel.members)}
                                    count={channel.messageCount.toLocaleString('en-US')}
                                    detail={perDay(channel.messagesPerDay)}
                                />
                            {:else}
                                <LeaderboardItem
                                    position={i}
                                    avatarURL={generateAvatarURL(channel.userData.avatar, channel.userData.id, channel.userData.discriminator)}
                                    name={channel.userData.username}
                                    discriminator={hasDiscriminator(channel.userData.discriminator) ? channel.userData.discriminator : null}
                                    count={channel.messageCount.toLocaleString('en-US')}
                                    detail={channel.messagesPerDay === undefined ? null : perDay(channel.messagesPerDay)}
                                />
                            {/if}
                        {/each}
                    </Leaderboard>
                </Card>
                <Card name="top-channels">
                    <Leaderboard title="Top Channels" description="The channels you chat the most in!" more={$data.topChannels.length > shownChannels ? () => shownChannels += 10 : null}>
                        {#each $data.topChannels.slice(0, shownChannels) as channel, i}
                            <LeaderboardItem
                                position={i}
                                name={channel.name}
                                guild={channel.guildName}
                                count={channel.messageCount.toLocaleString('en-US')}
                                channel
                            />
                        {/each}
                        {#if $data.topChannels.slice(0, shownChannels).some((channel) => channel.fromActivity)}
                            <p class="note">A deleted-channel isn't in your package, so it was most likely deleted. Its messages are counted from your activity, which leaves out replies, so the real count can be higher.</p>
                        {/if}
                    </Leaderboard>
                </Card>

                {#if $data.topGuilds}
                    <Card name="top-servers">
                        <Leaderboard title="Top Servers" description="The servers you chat the most in!" more={$data.topGuilds.length > shownGuilds ? () => shownGuilds += 10 : null}>
                            {#each $data.topGuilds.slice(0, shownGuilds) as guild, i}
                                <LeaderboardItem
                                    position={i}
                                    name={guild.name}
                                    count={guild.messageCount.toLocaleString('en-US')}
                                    server
                                />
                            {/each}
                            {#if $data.topGuilds.slice(0, shownGuilds).some((guild) => guild.fromActivity)}
                                <p class="note">An Unknown server isn't in your package: you left it or it was deleted. The messages of its deleted channels are counted from your activity, which leaves out replies, so the real count can be higher.</p>
                            {/if}
                        </Leaderboard>
                    </Card>
                {/if}

                <!-- Data read before the top words had only the two favorite ones. -->
                {#if $data.favoriteWords.length > 2}
                    <Card name="top-words">
                        <Leaderboard title="Top Words" description="The words you use the most!">
                            {#each $data.favoriteWords as word, i}
                                <LeaderboardItem
                                    position={i}
                                    name={word.word}
                                    count={word.count.toLocaleString('en-US')}
                                    unit="times"
                                />
                            {/each}
                        </Leaderboard>
                    </Card>
                {/if}

                <!-- No year when the browser can't read any message time. -->
                {#if $data.messageCountPerYear && Object.keys($data.messageCountPerYear).length}
                    <Card name="years">
                        <h1>Your Discord Years</h1>
                        <p>{ Object.keys($data.messageCountPerYear).reduce((busiest, year) => $data.messageCountPerYear[year] > $data.messageCountPerYear[busiest] ? year : busiest) } is the year you sent the most messages!</p>
                        <Chart data={{
                            labels: Object.keys($data.messageCountPerYear),
                            datasets: [
                                {
                                    name: 'Messages',
                                    values: Object.values($data.messageCountPerYear)
                                }
                            ]
                        }} axisOptions="{{
                            xAxisMode: 'tick'
                        }}" type="bar" />
                    </Card>
                {/if}

                <Card name="about">
                    <div style="text-align: center;">
                        <h2>About this project</h2>
                        <p>Discord Data Package Explorer is a free, ad-free and <a href="https://github.com/Androz2091/discord-data-package-explorer" target="_blank" class="text-discord" style="text-decoration: none;">open source</a> website made with Svelte.</p>
                        <p>These are all the developers who contributed to the creation of DDPE!</p>
                    </div>

                    <div class="contributors">
                        {#await getGitHubContributors()}
                            <p>Loading...</p>
                        {:then users}
                            {#each users as user}
                                <div use:useTooltip={tooltip(user.username)}>
                                    <a href="{user.url}" target="_blank">
                                        <div class="contributors-item" style="background-image: url('{user.avatar}');"></div>
                                    </a>
                                </div>
                            {/each}
                        {:catch}
                            <div use:useTooltip={tooltip('Androz2091')}>
                                <a href="https://github.com/Androz2091">
                                    <div class="contributors-item" style="background-image: url('https://avatars.githubusercontent.com/u/42497995?s=460&u=86b6310688c5e05140c6d12902d878cacdcf93db&v=4');"></div>
                                </a>
                            </div>
                        {/await}
                    </div>
                </Card>
            </div>
            {#if ShareSheet}
                <svelte:component this={ShareSheet} source={$data} onClose={closeShareSheet} onShared={() => (shared = true)} />
            {/if}
        {/if}
    </div>

    <style>
        .statistics {
            margin-top: 5rem;
            color: white;
            padding: 20px;
        }

        h3 {
            margin-left: 10px;
        }

        .hint {
            color: #f9a825;
        }

        .note {
            color: #b9bbbe;
        }

        .share {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            width: 100%;
            padding: 0.75rem;
            border: none;
            border-radius: 5px;
            background-color: var(--main-color);
            color: white;
            font: inherit;
            font-weight: 600;
            cursor: pointer;
        }

        .share svg {
            width: 20px;
            height: 20px;
        }

        /* `main.css` fills every path. */
        .share path {
            fill: none;
        }

        .dumpus {
            display: flex;
            align-items: center;
            justify-content: space-evenly;
            gap: 20px;
        }

        .dumpus li {
            margin: 6px 0;
        }

        /* `main.css` colors every link. */
        .dumpus-open {
            display: inline-block;
            padding: 0.75rem 1.25rem;
            border-radius: 5px;
            background-color: #7dd3fc;
            color: #020617 !important;
            font-weight: 600;
        }

        /* Down to the card's edge, where the picture's pages are cut. */
        .dumpus img {
            align-self: flex-end;
            max-width: 100%;
            height: auto;
            margin-bottom: -20px;
        }

        .cards {
            display: grid;
            grid-gap: 10px;
        }

        .contributors {
            display: flex;
            flex-direction: row;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;

            margin-top: 5px;

            border-radius: 10px;
        }

        .contributors-item {
            width: 50px;
            height: 50px;

            margin-top: 5px;
            margin-bottom: 5px;
            margin-right: 5px;
            margin-left: 5px;

            border-radius: 100%;
            background-color: #373c42;
            background-size: contain;
            cursor: pointer;
        }

        @media (max-width: 1000px) {
            .dumpus {
                flex-direction: column;
            }

            .dumpus img {
                align-self: center;
            }
        }

        @media (min-width: 600px) {
            .cards {
                grid-template-columns: repeat(11, 1fr);
            }
        }
    </style>
