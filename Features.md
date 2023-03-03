**AstroTogether** will facilitate the creation and management of ad-hoc observing events:
  * Club-setup and management will be via a Blazor WASM site
    * An API for user import and management will also be provided
    * Each club must have at least one "Club-Admin" user
      * Club-Admins may perform group CRUD, subject to policy
    * Each club configures maps, images, notes, contact info, permits, etc.
      * There will be no app-based administration of this info
    * "I Will Attend" polls administered by event coordinators
  * User interaction will be through a MAUI (Android + iPhone) app
    * The app will look similar to WhatsApp
    * Users may self-register or receive invites via an email => opt-in mechanism
    * Users may request to be part of one or more "crews"
      * Depending upon policy, crew-membership may be automatic or curated
      * An opt-in email workflow may be globally enabled
    * Email address + password sign-in, via Azure AD B2C
      * Social sign-in via Facebook, Twitter, Google, too?!?
    * Site details, with maps, pictures and shared notes
      * A club-specific library of shared observing site info will be maintained 
  * Attendees of a given event share a single group chat
    * Crew members may create private channels amongst themselves
    * Event invites may be sent out via an email link
  * Technology:
    * Android / iPhone app written in MAUI
    * Open-source 
    * Multi-tenant
    * Cloud functionality hosted in Azure
    * A simple SQL Server-hosted database
    * SignalR service 
    * Blob storage
    * Redis cache
    * Function app or Minimal API for web services
    * Blazor WASM app for administration
    * MAUI app distributed through Apple and Google Play stores


