<script lang="ts">
	import { onMount } from 'svelte';
	import { writable } from 'svelte/store';
	import type { Writable } from 'svelte/store';
	import SearchBar from '$lib/components/SearchBar.svelte';
	import PdfBlock from '$lib/components/PdfBlock.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import { PdfBookResult } from '$lib/classes/PdfBookResult';
	import { searchQueryWritable } from '$lib/store';
	import type { ISearchData } from '$lib';
	import type { BookWithTOC } from '$lib/types';
	import { page } from '$app/state';

	let selectedSubjectString = $state('');
	let pdfSubjectsStrings_Array: string[] = $state([]);
	let pdfBooksWithTOC_Array: Writable<BookWithTOC[]> = writable([]);
	let pdfBookStrings_Array: Writable<string[]> = writable([]);
	let pdfBookCheckedStrings_Array: string[] = $state([]);
	let mySearchData = $state<ISearchData | string>({
		message: '',
		results: {},
		total: 0
	});
	let isLoading: boolean = $state(false);
	let pagesReturned_pdfBookResults: (PdfBookResult | null)[] = $state([]);
	let pagesReturnedFromSearch_pdfBookResults: (PdfBookResult | null)[] = $state([]);
	let activeTab: string = $state('pdfs');
	let checkedResults: PdfBookResult[] = $state([]);
	let checkedResultsGroup: PdfBookResult[] = $state([]);
	let isCheckAllResults: boolean = $state(false);
	let pdfLimit: number = 25;
	let totalCount = $derived(pagesReturned_pdfBookResults.length / 3);
	let expandedBookTitle: string | null = $state(null);
	let folderName = $state("");

	function getCarouselGroupForMatch(
		allResults: (PdfBookResult | null)[],
		matchIndex: number
	): (PdfBookResult | null)[] {
		//was PdfBookResult
		return [
			allResults[matchIndex - 1] || null,
			allResults[matchIndex],
			allResults[matchIndex + 1] || null
		];
	}

	// onMount - Load subjects from Tauri DB and initialize
	onMount(async () => {
		try {
			const { getSubjects } = await import('$lib/tauri-db');
			pdfSubjectsStrings_Array = await getSubjects();

			if (pdfSubjectsStrings_Array.length > 0) {
				console.log('In onMount, subjects loaded:', pdfSubjectsStrings_Array);
				selectedSubjectString = pdfSubjectsStrings_Array[0]; // Set default to the first subject
				// Automatically trigger the fetch for the first subject
				handleLoadPdfTitlesFromSubject(selectedSubjectString);
			}
		} catch (error) {
			console.error('Error loading subjects:', error);
		}
	});

	function openTab(tabName: string): void {
		//console.log('Open tab:', tabName);
		activeTab = tabName;
	}

	function handleSubjectChange(event: Event): void {
		const target = event.target as HTMLInputElement;
		const subject: string = target.value;
		selectedSubjectString = subject;

		if (subject) {
			// Trigger fetching based on subject
			handleLoadPdfTitlesFromSubject(subject);
		} else {
			pdfBookStrings_Array.set([]); // Clear the PDF books if no subject is selected
		}
	}

	//handleLoadPdfTitlesFromSubject - takes a subject as argument and calls Tauri
	//command to return the titles and table of contents of those pdf books by subject which
	//is the folder name.
	// handleLoadPdfTitlesFromSubject(subject: string): Promise<void>
	async function handleLoadPdfTitlesFromSubject(subject: string): Promise<void> {
		try {
			pagesReturned_pdfBookResults = [];
			const { getBookTitlesBySubject } = await import('$lib/tauri-db');
			const data: BookWithTOC[] = await getBookTitlesBySubject(subject);

			pdfBooksWithTOC_Array.set(data || []);
			// Also maintain the string array for backward compatibility with existing code
			pdfBookStrings_Array.set(data.map((book) => book.bookTitle) || []);
		} catch (error) {
			console.error('Error fetching PDF titles:', error);
		}
	}

	//This refers to the spinner - it is a callback for the +page.svelte component
	//or parent that is set in the SearchBar component below - onloadingChange={handleLoadingChange}
	//SearchBar component calls - onloadingChange?.(loading); loading is a boolean.
	//Below there is an - if isLoading is true or false which displays the spinner.
	function handleLoadingChange(loading: boolean): void {
		isLoading = loading;
	}

	function cleanTextSpacing(text: string): string {
		if (!text) return text;

		let cleaned = text.replace(/\b(\w)\s+(?=\w)/g, (match, char, offset, string) => {
			const nextChar = string[offset + match.length];
			if (nextChar && nextChar === nextChar.toLowerCase() && char.length === 1) {
				return char; // Remove the space
			}
			return match; // Keep the space (it's a normal word boundary)
		});

		// Second, collapse multiple consecutive spaces into a single space
		cleaned = cleaned.replace(/\s{2,}/g, ' ');

		return cleaned.trim();
	}

	//This is a callback for +page.svelte or the parent component to the
	//SearchBar child component. SearchBar below onsearchResults={handleLoadPdfDataFromPdfTab}.
	//In SearchBar component - onsearchResults?.(result);
	//The result is passed as searchResults and when that variable is set with the results,
	//it executes the below function through it being used as a callback with the data
	//in results. mySearchData, being json data, is taken in by mySearchData, which uses 2
	//interfaces to configure with the json data. Lastly, it steps through the array to
	//input the pdf attributes into creating a PdfBookResult object that is than stored into
	function handleLoadPdfBlockData(data: ISearchData | string): void {
		mySearchData = data;
		//console.log('Received search results in parent(mySearchData):', mySearchData);

		// Clear checkedResults when a new search is performed
		checkedResults = [];
		checkedResultsGroup = [];
		isCheckAllResults = false;
		//console.log('Cleared checkedResults for new search');

		// Type guard to check if it's a string
		if (typeof mySearchData === 'string') {
			// Handle string cases
			if (mySearchData === 'noSearchTermAndNoPdfs') {
				//console.log('Both search term and PDFs are missing');
				alert('Add a Search Word and choose a Pdf book/books');
			} else if (mySearchData === 'noPdfCheckBoxesChecked') {
				//console.log('NO Pdfs chosen');
				alert('Choose a Pdf.');
			} else if (mySearchData === 'pdfsOverLimit') {
				alert('Pdf book search limit is ' + pdfLimit);
			} else if (mySearchData === 'noSearchTerm') {
				//console.log('No search term provided');
				alert('Add a Search Term');
			}
			return;
		}

		if (mySearchData.results != null && Object.keys(mySearchData.results).length > 0) {
			let pagesReturned_arrayISearchData: any = undefined;
			pagesReturned_arrayISearchData = Object.keys(mySearchData.results);
			pagesReturned_pdfBookResults = [];
			if (pagesReturned_arrayISearchData != null) {
				for (let i = 0; i < pagesReturned_arrayISearchData.length; i++) {
					const carouselItems = mySearchData.results[pagesReturned_arrayISearchData[i]];
					const bookTitle = pagesReturned_arrayISearchData[i];

					// Iterate through carousel array which may contain null values
					for (const item of carouselItems) {
						if (item === null) {
							// Add null placeholder to maintain carousel structure
							pagesReturned_pdfBookResults.push(null as any);
						} else {
							const { pageNum, text } = item;
							//const cleanedText = cleanTextSpacing(text);
							const sentence = findSentenceForPdfPage(text, $searchQueryWritable);
							pagesReturned_pdfBookResults.push(
								new PdfBookResult(bookTitle, pageNum, sentence, text)
							);
						}
					}
				}
			} else {
				pagesReturned_pdfBookResults = [];
			}
		} else {
			alert('Search returned 0 for ' + $searchQueryWritable);
		}
		pagesReturnedFromSearch_pdfBookResults = pagesReturned_pdfBookResults.filter(
			(page, idx) => idx % 3 == 1
		);
	}

	//In clicking the Download button displayed in the Results tab, this function is executed. The checkedResults
	//data is initialized through the handleCheckboxChangeForPdfBlock function below. handleCheckboxChangeForPdfBlock is
	//a callback for the +page.svelte component or parent to the PdfBlock component or child.
	//Below -> <PdfBlock {result} ondelete={handleDeleteForPdfBlock} onchange={(result, checked) => handleCheckboxChangeForPdfBlock(result, checked)}
	//checkedResults is formatted below to set the downloaded text in a more readable manner.
	async function handleDownloadPdfsForPdfBlock(): Promise<void> {
		console.log('In handleDownloadPdfsForPdfBlock');
		if (checkedResultsGroup.length === 0) {
			alert('Please select at least one PDF block to download');
			return;
		}

		const today = new Date().toISOString().split('T')[0];
		const downloadFolder = folderName.trim();
		if (
			downloadFolder === '.' ||
			downloadFolder === '..' ||
			/[<>:"/\\|?*]/.test(downloadFolder) ||
			Array.from(downloadFolder).some((character) => character.charCodeAt(0) < 32)
		) {
			alert('Enter a single folder name, such as history.');
			return;
		}

		const filenameQuery = $searchQueryWritable.replace(/[<>:"/\\|?*]/g, '-');
		const defaultFilename = `${filenameQuery}-${today}.txt`;

		const checkedPages: Array<{ bookTitle: string; pageNum: number; text: string }> = [];

		// Get references to all PdfBlock components and collect checked pages from their carousels
		const pdfBlockElements = document.querySelectorAll('.pdf-block');
		let blockIdx = 0;
		console.log('checkedBlocks is length ' + pdfBlockElements.length);
		console.log('pagesReturned_pdfBookResults.length is ' + pagesReturned_pdfBookResults.length);
		// Iterate through all results to find match pages and get their carousel checked state
		for (let idx = 0; idx < pagesReturned_pdfBookResults.length; idx++) {
			if (idx % 3 === 1) {
				// This is a match page
				const matchResult = pagesReturned_pdfBookResults[idx];

				// Skip if matchResult is null
				if (matchResult === null) continue;

				// Check if the match result itself is in checkedResultsGroup
				console.log('checkedResultsGroup length is ' + checkedResultsGroup.length);
				if (checkedResultsGroup.includes(matchResult)) {
					const carouselGroup = getCarouselGroupForMatch(pagesReturned_pdfBookResults, idx);

					// Add all non-null pages from this carousel group
					for (const page of carouselGroup) {
						if (page) {
							checkedPages.push({
								bookTitle: matchResult.bookTitle,
								pageNum: page.pageNum,
								text: page.pageText
							});
						}
					}
				}
			}
		}

		//Sort checked pages by pageNum and bookTitle to maintain order
		checkedPages.sort((a, b) => {
			if (a.bookTitle === b.bookTitle) {
				return a.pageNum - b.pageNum;
			}
			return a.bookTitle.localeCompare(b.bookTitle);
		});

		//Javascript, using filter,map, or forEach automatically initializes page,index,and array
		//if you add them as parameters. 1st position is the object, 2nd is the index, 3rd is original array
		const uniqueCheckedPages = checkedPages.filter((page, index, array) => {
			// If this is the first item → always keep it
			if (index === 0) return true;

			const previous = array[index - 1];

			// Remove only if: same book AND same pageNum as the one right before
			if (page.bookTitle === previous.bookTitle && page.pageNum === previous.pageNum) {
				return false; // remove this duplicate
			}

			return true; // keep it
		});

		const checkedResultsContent = uniqueCheckedPages
			.map((page) => `${page.bookTitle}, Page ${page.pageNum}\n${page.text}`)
			.join('\n\n');

		try {
			const { homeDir, join } = await import('@tauri-apps/api/path');
			const { save } = await import('@tauri-apps/plugin-dialog');
			const { mkdir, writeTextFile } = await import('@tauri-apps/plugin-fs');

			const downloadRoot = await join(await homeDir(), 'Media', 'pdfDocSearch');
			const downloadDir = downloadFolder ? await join(downloadRoot, downloadFolder) : downloadRoot;
			await mkdir(downloadDir, { recursive: true });

			const filePath = await save({
				defaultPath: await join(downloadDir, defaultFilename),
				filters: [
					{
						name: 'Text',
						extensions: ['txt']
					}
				]
			});

			if (filePath) {
				await writeTextFile(filePath, checkedResultsContent);
				//console.log('File saved successfully to:', filePath);
				alert('File downloaded successfully!');
			}
		} catch (error) {
			console.error('Error saving file:', error);
			alert('Error saving file: ' + error);
		}
	}

	const findSentenceForPdfPage = (text: string, subject: string): string => {
		if (!text || !subject) return 'No page text or sentence found';

		const errSubject = subject.toLowerCase();
		// Word boundary regex for the search term
		const sub = `\\b${subject}\\b`;

		const sentenceRegex = new RegExp(`[^.?!]*${sub}[^.?!]*(?:[.?!]|$)`, 'gi');
		const match = sentenceRegex.exec(text);

		if (match) {
			let sentence = match[0].trim();
			// Replace the search term with highlighted version
			const highlightedSentence = sentence.replace(
				new RegExp(sub, 'gi'),
				(m) => `**********${m}**********`
			);
			return highlightedSentence;
		} else {
			return `No sentence found containing "${errSubject}".`;
		}
	};

	//This checks all of the pdf book titles from the pdf tab.
	//<input type="checkbox" id="checkall-id" bind:checked={isCheckAll}
	//onchange={handleCheckAll}/>
	// If the Pdf tab is open, this checkbox will appear. isCheckAll is initialized on
	//change from a $derived rune functionality. If there is equality in the derived
	//attributes, the isAllChecked is updated to true, to than execute and update the
	//isCheckAll to true.
	function handleCheckAll(event: Event): void {
		const target = event.target as HTMLInputElement;
		const checked = target.checked;

		if (checked) {
			pdfBookCheckedStrings_Array = $pdfBookStrings_Array;
		} else {
			pdfBookCheckedStrings_Array = [];
		}
	}

	//handleCheckAllResults(event: Event): void
	//Handles checking/unchecking all PdfBlock results in the Results tab.
	function handleCheckAllResults(event: Event): void {
		const target = event.target as HTMLInputElement;
		const checked = target.checked;

		// Update each result's checked state
		pagesReturned_pdfBookResults.forEach((result) => {
			if (result !== null) {
				result.isChecked = checked;
			}
		});

		// Force reactivity by reassigning the entire array with spread
		pagesReturned_pdfBookResults = [...pagesReturned_pdfBookResults];

		// Update checkedResultsGroup based on checked state
		if (checked) {
			checkedResultsGroup = pagesReturned_pdfBookResults.filter(
				(result) => result !== null
			) as PdfBookResult[];
		} else {
			checkedResultsGroup = [];
		}
	}

	//handleCheckboxChangeForResults(result: PdfBookResult, checked: boolean): void
	//Callback from PdfBlock when individual checkbox is toggled.
	function handleCheckboxChangeForResults(result: PdfBookResult, checked: boolean): void {
		result.isChecked = checked;

		if (checked) {
			if (!checkedResultsGroup.includes(result)) {
				checkedResultsGroup = [...checkedResultsGroup, result];
			}
		} else {
			checkedResultsGroup = checkedResultsGroup.filter((r) => r !== result);
			if (isCheckAllResults) {
				isCheckAllResults = false;
			}
		}
	}

	let isAllChecked = $derived(
		pdfBookCheckedStrings_Array.length === $pdfBookStrings_Array.length &&
			$pdfBookStrings_Array.length > 0
	);

	function handleDeleteForPdfBlock(result: PdfBookResult): void {
		const idx = pagesReturned_pdfBookResults.indexOf(result);

		if (idx === -1 || idx % 3 !== 1) {
			return;
		}

		// Remove [previous, matched, next]
		pagesReturned_pdfBookResults.splice(idx - 1, 3);

		// Rebuild list containing only matched/current pages
		pagesReturnedFromSearch_pdfBookResults = pagesReturned_pdfBookResults.filter(
			(page, index): page is PdfBookResult => index % 3 === 1 && page !== null
		);
	}

	// toggleBookExpansion(bookTitle: string): void
	// Toggles the expansion of a book's table of contents
	function toggleBookExpansion(bookTitle: string): void {
		if (expandedBookTitle === bookTitle) {
			expandedBookTitle = null;
		} else {
			expandedBookTitle = bookTitle;
		}
	}
</script>

<svelte:head>
	<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css" />
</svelte:head>

<div
	class="from-primary to-secondary relative grid min-h-screen grid-cols-3 grid-rows-[auto_auto_auto_1fr_auto] gap-1
bg-gradient-to-b p-1 [grid-template-areas:'routing_routing_routing'_'header_header_header'_'download-r-checkall-buttons_tab-bar_pdfsubjects-dropdnlist'_'tab-content_tab-content_tab-content'_'footer_footer_footer']"
>
	{#if activeTab == 'results'}
		<div
			class="ml-[15%] flex flex-col items-start justify-start gap-2 pb-2 [grid-area:download-r-checkall-buttons] sm:flex-row sm:items-end"
		>
			<input
				type="checkbox"
				id="checkall-results-id"
				bind:checked={isCheckAllResults}
				onchange={handleCheckAllResults}
				class="shadow-soft mb-2 ml-5 h-5 w-5 scale-150 cursor-pointer"
			/>
			<input
				type="button"
				id="download-id"
				value="Download"
				onclick={handleDownloadPdfsForPdfBlock}
				class="font-comic shadow-soft mb-1 ml-5 cursor-pointer rounded-md border-[#333333] bg-[#3e228c] px-4
        py-2 !text-base text-white hover:bg-[#3206de] sm:!text-lg md:!text-xl lg:!text-2xl"
			/>
			<input
				id="folderName"
				type="text"
				placeholder="Folder Name"
				bind:value={folderName}
				class="rounded border-2 border-gray-300 p-2 w-48 h-12 placeholder:text-gray-300 placeholder:text-2xl"
			/>
		</div>
	{:else}
		<div class="ml-[15%] flex items-end justify-start pb-2 [grid-area:download-r-checkall-buttons]">
			<input
				type="checkbox"
				id="checkall-id"
				checked={isAllChecked}
				onchange={handleCheckAll}
				class="shadow-soft mb-2 ml-5 h-5 w-5 scale-150 cursor-pointer"
			/>
		</div>
	{/if}
	<div class="header text-center [grid-area:header]">
		<h1
			class="font-comic !text-6xl font-normal tracking-wider text-red-500"
			style="text-shadow: 0px 8px 8px rgba(0, 0, 0, 0.3);"
		>
			Pdf Search TS
		</h1>
		{#if activeTab !== 'results'}
			<SearchBar
				selectedSubject={selectedSubjectString}
				pdfBookTitles={pdfBookCheckedStrings_Array}
				onsearchResults={handleLoadPdfBlockData}
				onloadingChange={handleLoadingChange}
			/>
		{/if}
		{#if isLoading}
			<div class="spinner-overlay tw-spinner-overlay">
				<div class="spinner custom-spinner"></div>
			</div>
		{/if}
	</div>
	{#if activeTab !== 'results'}
		<div
			class="pdfsubjects-dropdnlist mr-[15%] ml-auto flex
       w-50 flex-col items-end justify-end text-base [grid-area:pdfsubjects-dropdnlist]"
		>
			<label
				for="pdf-options"
				id="pdf-label"
				class="pdf-label font-comic tracking-wider2 mb-1 w-full self-start text-center
           !text-xl font-black text-gray-900">PDF Subjects:</label
			>
			<select
				onchange={handleSubjectChange}
				class="font-comic w-full rounded-md border border-gray-300 bg-gray-100 p-1 !text-base sm:!text-lg md:!text-xl lg:!text-2xl"
			>
				<!-- <option value="" disabled>Select a subject</option> -->
				{#each pdfSubjectsStrings_Array as pdfSubject}
					<option id="pdfsubject" class="pdfsubject font-comic" value={pdfSubject}
						>{pdfSubject}</option
					>
				{/each}
			</select>
		</div>
	{:else}
		<div class="mb-4 flex w-full justify-end [grid-area:pdfsubjects-dropdnlist]">
			<div class="total-count mr-20 h-auto w-auto rounded-md sm:ml-0 sm:h-10 sm:w-36">
				<p
					class="font-comic text-red m-0 w-full overflow-visible text-right !text-base font-light whitespace-nowrap sm:text-center
           sm:!text-lg md:!text-xl lg:!text-2xl"
				>
					Results {totalCount}
				</p>
			</div>
		</div>
	{/if}
	<div
		class="tab-bar mt-2 flex h-10 w-full justify-center
       rounded-md bg-white [grid-area:tab-bar]"
	>
		<div class="w3-row w-full rounded-md" role="tablist">
			<button
				type="button"
				onclick={() => openTab('pdfs')}
				role="tab"
				aria-selected={activeTab === 'pdfs'}
				class="w3-half tablink w3-bottombar w3-hover-light-grey w3-padding
          font-comic tracking-wider2 w-1/2 rounded-md bg-white text-center !text-base font-normal sm:!text-lg md:!text-xl
          lg:!text-2xl {activeTab === 'pdfs' ? 'active w3-border-green' : ''}"
			>
				Pdfs
			</button>
			<button
				type="button"
				onclick={() => openTab('results')}
				role="tab"
				aria-selected={activeTab === 'results'}
				class="w3-half tablink w3-bottombar w3-hover-light-grey w3-padding
          font-comic tracking-wider2 w-1/2 rounded-md bg-white text-center !text-base font-normal sm:!text-lg md:!text-xl
          lg:!text-2xl {activeTab === 'results' ? 'active w3-border-green' : ''}"
			>
				Results
			</button>
		</div>
	</div>
	<div
		class="tab-content mt-3 mr-[5%] ml-[5%] w-[90%] rounded-lg bg-white p-2 [grid-area:tab-content]"
	>
		<div
			id="pdfs"
			class="w3-container tab w-full max-w-full overflow-hidden"
			style:display={activeTab === 'pdfs' ? 'block' : 'none'}
		>
			{#if $pdfBooksWithTOC_Array.length > 0}
				<ul class="pdf-titles-list m-0 w-full list-none p-0 text-left">
					{#each $pdfBooksWithTOC_Array as book}
						<li class="pdf-title-block mb-2 w-full max-w-full border-b border-gray-300">
							<!-- DEBUG: Book data -->
							<!-- {JSON.stringify(book)} -->
							<div
								class="flex w-full max-w-full cursor-pointer items-start gap-2 pt-1 pb-1 hover:bg-gray-100"
								onclick={() => toggleBookExpansion(book.bookTitle)}
								role="button"
								tabindex="0"
								style:color={expandedBookTitle === book.bookTitle ? 'blue' : 'inherit'}
							>
								<input
									type="checkbox"
									id={book.bookTitle}
									class="pdf-title-item mt-1 h-4 w-4 flex-shrink-0 scale-150 cursor-pointer"
									bind:group={pdfBookCheckedStrings_Array}
									value={book.bookTitle}
									onclick={(e) => e.stopPropagation()}
								/>
								<span
									class="pdf-title-label font-comic pl-4 tracking-wider2 overflow-wrap-anywhere max-w-full min-w-0 
									flex-1 overflow-hidden !text-base leading-tight font-bold break-words sm:!text-lg md:!text-xl lg:!text-2xl
									"
									>{book.bookTitle}</span
								>
							</div>

							<!-- Expandable Table of Contents -->
							{#if expandedBookTitle === book.bookTitle && book.tableOfContents && book.tableOfContents.length > 0}
								<div class="toc-expansion mt-2 rounded border border-gray-200 bg-gray-50 p-4">
									<h3 class="font-comic mb-2 text-lg font-bold">Book Context</h3>
									<ul class="m-0 list-none p-0">
										{#each book.tableOfContents as entry}
											<li class="font-comic py-1 text-2xl">{entry}</li>
										{/each}
									</ul>
								</div>
							{:else if expandedBookTitle === book.bookTitle && (!book.tableOfContents || book.tableOfContents.length === 0)}
								<div class="toc-expansion mt-2 rounded border border-gray-200 bg-gray-50 p-4">
									<p class="font-comic text-gray-500 italic">
										No table of contents available for this book.
									</p>
								</div>
							{/if}
						</li>
					{/each}
				</ul>
			{/if}
		</div>
		<!-- (result.bookTitle + '-' + result.pageNum) -->
		<div
			id="results"
			class="w3-container tab w-full max-w-full overflow-hidden"
			style:display={activeTab === 'results' ? 'block' : 'none'}
		>
			{#each pagesReturned_pdfBookResults as result, idx}
				<!-- Only show match pages (at indices 1, 4, 7... which is where idx % 3 === 1) and skip nulls -->
				{#if result !== null && idx % 3 === 1 && !result.sentence.includes('No sentence found containing')}
					{@const carouselGroup = getCarouselGroupForMatch(pagesReturned_pdfBookResults, idx)}
					<PdfBlock
						{result}
						isChecked={checkedResultsGroup.includes(result)}
						oncheckchange={handleCheckboxChangeForResults}
						ondelete={handleDeleteForPdfBlock}
						{carouselGroup}
					/>
				{/if}
			{/each}
		</div>
	</div>

	<div class="footer [grid-area:footer]">
		<Footer />
	</div>
</div>
