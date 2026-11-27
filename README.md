# MONSOONMESH-AI-GOA-BUILDATHON
MONSOONMESH AI – Predictive Urban Flood Prevention and Drainage Intelligence | Goa Buildathon 2027


# MonsoonMesh AI: presentation script (60–90 s per slide)

## Slide 1

Good morning judges. Our problem is simple to say: we react to flooding after it happens. In Indian cities, drains are often blocked by waste and silt, rainfall arrives, and only then do complaints begin. The National Disaster Management Authority’s 2010 guidelines note that older drains were designed for modest rainfall and that poor maintenance and solid waste reduce their capacity. In Goa, local press repeatedly reports waterlogging in Panaji and Ribandar tied to clogged drains, and delays in desilting. We are not claiming damage figures. Our hypothesis is that blocked drainage, heavy rain, late maintenance and fragmented reporting combine to raise waterlogging vulnerability, and that earlier evidence of blockages can help maintenance teams act before the rain. AI matters here because the evidence arrives as photos, voice notes and messy text, which are hard to triage manually at scale.

## Slide 2

MonsoonMesh AI turns scattered drainage evidence into a prioritized maintenance plan. A resident reports a drain with a photo, text, location, and optionally voice. Six modules follow. AI Drain Vision reads the photo for visible obstruction. Citizen Reporting structures multilingual reports. Rainfall Intelligence pulls the hourly forecast for that location from Open-Meteo. Geospatial Risk Intelligence clusters nearby reports and computes transparent, experimental risk indicators. The AI Maintenance Agent drafts ranked tasks with plain-language reasons, and a human approves them. Finally, Repair Verification compares before and after photos. Each module has a clear input and a useful output, and each is labelled by whether it is an AI model, an external API or plain transparent logic, so judges can see exactly where AI is used.

## Slide 3

This is our key slide. Existing approaches are valuable. Complaint portals log and route issues. Flood-mapping platforms such as MIT’s RiskMap India, active from 2016 to 2019, gather confirmed flood reports from social media onto a public map during events. We are not saying they lack value. What we propose is a different combination and workflow: detect visible drain obstruction from photos, analyze it, prioritize with transparent indicators that include rainfall forecast context, let a human act, and then verify the repair with a second photo. The six differentiators are multimodal evidence analysis, clustering of reports, drain condition combined with rainfall context, an explainable risk engine, an AI-assisted maintenance workflow and before-and-after verification. Our statement: we aim to move drainage management from isolated incident reporting towards evidence-driven preventive action.

## Slide 4

Our users are municipal authorities, disaster management teams, residents, sanitation and maintenance crews, local businesses and flood-vulnerable communities. For each group we name the problem we target, how the platform helps and the benefit we expect. These problems are hypotheses that we would confirm with stakeholders. The intended outcomes are earlier identification of obstruction, better prioritization, more organized reporting, fewer duplicate reports, verified repairs and better preparedness. We are careful not to invent improvement percentages. Instead we propose six measurable evaluation targets: detection precision, report verification time, duplicate identification rate, maintenance completion rate, repair verification rate, and how well the risk indicators line up with recorded incidents. These are targets to measure, not results we have achieved.

## Slide 5

Here is the architecture. Inputs are images, text, voice, location and the Open-Meteo weather forecast, which is an external API that is free for non-commercial use. The AI processing layer uses Gemini Vision or a similar pretrained model for drain photos, an LLM for structuring reports and Whisper or an equivalent for voice. The intelligence layer is deliberately transparent: scikit-learn clustering and rule-based risk indicators that we label experimental, plus LLM-drafted maintenance recommendations that rules rank and a human approves. The action layer holds tasks, a Leaflet map dashboard and repair verification. Data lives in PostgreSQL or Supabase with audit records of every AI output and approval. The platform is Next.js, Tailwind and FastAPI, with keys kept server-side. The colors show which parts are AI, which are APIs and which are plain logic. We added no technology just to sound advanced.

## Slide 6

Our plan is designed to be realistic for 36 hours. Hours zero to four set up architecture, database and the UI shell. Four to ten deliver image reporting and vision analysis. Ten to sixteen add the weather API and report processing. Sixteen to twenty-two build the map and the transparent risk engine. Twenty-two to twenty-eight add maintenance recommendations and repair verification. The last eight hours are integration, testing, deployment and the live demonstration. Roles are split across AI, frontend, backend and integration, and can combine if the team is smaller. We commit to six MVP features that form one end-to-end demo path. Voice input, multilingual interface and work-order export are optional and will be cut first if time runs short. That scoping is how we keep the plan feasible.

## Slide 7

Here is the live demo scenario. A resident notices waste piled in a neighborhood drain and submits a photo with location, and optionally a voice note. Vision AI reads the visible obstruction and reports type and severity, flagged for human check. The system then checks for similar nearby reports and pulls the rainfall forecast. Transparent, experimental risk indicators produce a suggested priority with the reasons shown. A maintenance officer approves a task. After cleaning, a second photo is submitted and the AI helps verify the visible improvement, with a human confirming. The five panels are proposed mockups with sample data, not screenshots of a finished application. In the finale we will run this exact path live with test images.

## Slide 8

We would start small and scale with evidence. Phase one is the hackathon MVP. Phase two is a small monitored neighborhood pilot with volunteer reporters and local permission. Phase three is validation using verified drain observations, rainfall records and historical incidents; only then can we judge whether the risk indicators mean anything. Phase four is collaboration with local authorities and maintenance teams, and we claim no partnerships today. Phase five is expansion to other suitable cities, which needs local data and re-validation. Future possibilities such as edge AI cameras, sensors, digital twins and better flood models each require appropriate data, testing and partnerships. MonsoonMesh AI: identify the problem, understand the risk, prioritize prevention. Thank you.
