# Rust miner crate contracts

These are the public seams. Each crate owns its internals; do not edit another
crate's files. Match these names so the workspace integrates without adapters.

## gpp-core

```rust
pub const PROTOCOL_VERSION: &str = "1.0.0";
pub const MAX_FRAME_BYTES: usize = 262_144;
pub const PARENT_ANN_BYTES: usize = 34_816;

pub struct Error { pub code: String, pub message: String, pub category: Category,
                   pub retryable: bool, pub detail: Option<ErrorDetail> }
pub enum Category { Auth, Protocol, Pool, Provider, Scorer, Config, Transport, Internal }

pub struct Envelope { pub version: u8, pub kind: String, pub id: String,
                      pub timestamp: u64, pub payload: rmpv::Value }

pub fn decode_envelope(bytes: &[u8]) -> Result<Envelope, Error>;
pub fn encode_envelope(envelope: &Envelope) -> Result<Vec<u8>, Error>;
pub fn decode_payload<T: serde::de::DeserializeOwned>(payload: &rmpv::Value) -> Result<T, Error>;

pub struct Hello { pub protocol_version: String, pub client_version: String,
                   pub platform: String, pub arch: String,
                   pub capabilities: Vec<String>, pub auth: Auth,
                   pub accounting_mode: Option<String>, pub resume_token: Option<String> }
pub struct Auth { pub rig_token: String }
pub struct Welcome { pub session_id: String, pub protocol_version: String,
                     pub capabilities: Vec<String>, pub server_time: u64,
                     pub heartbeat: Heartbeat, pub resume_token: Option<String>,
                     pub resumed: bool, pub limits: Limits,
                     pub rig_id: Option<String>, pub user_id: Option<String> }
pub struct Epoch { pub epoch: u64, pub phase: String, pub starts_at: u64, pub ends_at: u64 }
pub struct Job { pub job_id: String, pub epoch: u64, pub issued_at: u64, pub deadline: u64,
                 pub anchor: Anchor, pub seed: [u8; 32], pub parent: Parent,
                 pub task: Task, pub thresholds: Thresholds, pub nonce: NonceRange,
                 pub algorithm: Algorithm }
pub struct Parent { pub tick: u64, pub index: u32, pub score: String,
                    pub shift: Option<u8>, pub ann: Vec<u8> }
pub struct Task { pub topology_hash: [u8; 32], pub data_hash: [u8; 32],
                  pub artifact_url: String, pub artifact_sha256: [u8; 32], pub size_bytes: u64 }
pub struct JobCancel { pub job_id: String, pub reason: String, pub replacement_job_id: Option<String> }
pub struct Difficulty { pub pool: String, pub network: String, pub effective_from: u64 }
pub struct Share { pub job_id: String, pub solution: [u8; 32], pub nonce: String,
                   pub score: String, pub shift: u8, pub ranking: String,
                   pub parent_error: String, pub parent_shift: u8 }
pub struct Verdict { pub share_id: String, pub status: String, pub stage: String,
                     pub final_: bool, pub score: Option<String>, pub shift: Option<u8>,
                     pub reason_code: Option<String>, pub duplicate: bool,
                     pub credit: Option<String> } // wire decimal string, not Credit snapshot
pub struct Credit { pub epoch: u64, pub accepted_shares: u64, pub credited_score: String,
                    pub pending_score: String, pub unit: String }
pub struct Hashrate { pub sampled_at: u64, pub window_ms: u64,
                      pub hashes_per_second: String, pub devices: Vec<DeviceRate> }
pub struct DeviceRate { pub id: String, pub hashes_per_second: String }
pub struct Stats { pub pool_hashrate: Option<String>, pub miners: Option<u64>,
                   pub epoch_progress: Option<f64>, pub raw: rmpv::Value }
// Stats maps wire poolHashrate/minersOnline into these fields and retains the full payload.
pub struct Ping { pub nonce: u64 }
pub struct Pong { pub nonce: u64 }
pub struct Close { pub code: u16, pub reason: String, pub retryable: bool }
```

Message type strings: `hello`, `welcome`, `epoch`, `job`, `job_cancel`,
`difficulty`, `share`, `verdict`, `hashrate`, `credit`, `stats`, `ping`,
`pong`, `error`, `close`.

IDs: `new_ulid()`, `new_uuid_v7()`, `is_ulid`, `is_uuid_v7`.
Artifact: `decode_task_artifact(bytes) -> Result<TaskArtifact, Error>` with
targets and ANN bytes; exact format from the TypeScript artifact module.

## gpp-client

```rust
pub struct ClientConfig { pub ws_url: String, pub rig_id: String,
                          pub accounting_mode: Option<String>,
                          pub client_version: String, pub platform: String,
                          pub arch: String }
pub enum Command { SubmitShare(gpp_core::Share), Hashrate(gpp_core::Hashrate),
                   Ping, Reconnect, Stop }
pub enum Event { State(ConnectionState), Welcome(gpp_core::Welcome),
                 Epoch(gpp_core::Epoch), Job(gpp_core::Job),
                 JobCancel(gpp_core::JobCancel), Difficulty(gpp_core::Difficulty),
                 Credit(gpp_core::Credit), Verdict(gpp_core::Verdict),
                 Stats(gpp_core::Stats), Latency { rtt_ms: f64, offset_ms: f64 },
                 Error(gpp_core::Error), Closed { retryable: bool } }
pub enum ConnectionState { Connecting, Handshaking, Ready, Unassigned, Degraded, Closed }
pub struct ClientHandle { pub events: tokio::sync::mpsc::Receiver<Event>,
                          pub commands: tokio::sync::mpsc::Sender<Command> }
pub fn spawn(config: ClientConfig) -> ClientHandle;
```

Reconnect with backoff, one hello, subprotocol `gpp.v1`, text frames rejected,
frame size enforced. The pool is authoritative for job/credit.

## glyph-scorer

```rust
pub struct ScorerConfig { pub library_paths: Vec<PathBuf>, pub device: Device }
pub enum Device { Cpu, Gpu, Auto }
pub struct ScoreInput { pub targets: Vec<u8>, pub shift_limit: u8, pub parent_ann: Vec<u8>,
                        pub parent_shift: u8, pub parent_is_root: bool,
                        pub public_key: [u8; 32], pub nonce: [u8; 32],
                        pub anchor_digest: [u8; 32], pub threshold: u64 }
pub struct Score { pub score: u32, pub shift: u8, pub ranking: String,
                   pub parent_error: u32, pub parent_shift: u8 }
pub struct Scorer { /* library handle */ }
impl Scorer {
  pub fn load(paths: &[PathBuf], device: Device) -> Result<Self, gpp_core::Error>;
  pub fn init(&self, mining_seed: &[u8; 32]) -> Result<(), gpp_core::Error>;
  pub fn score(&self, input: &ScoreInput) -> Result<Score, gpp_core::Error>;
  pub fn metadata(&self) -> &ScorerMetadata;
}
pub struct ScorerMetadata { pub version: String, pub abi: u32, pub backend: String,
                            pub features: u32, pub path: PathBuf }
```

The scorer runs on a dedicated thread inside `mining`; it never uses a JS
worker. `score` must be callable repeatedly and `shutdown` on drop.

## mining

```rust
pub struct MiningConfig { pub rig_id: String, pub ws_url: String,
                          pub scorer_paths: Vec<PathBuf>, pub device: glyph_scorer::Device,
                          pub accounting_mode: Option<String>, pub client_version: String,
                          pub cache_dir: Option<PathBuf>, pub share_state_path: Option<PathBuf> }
pub enum MiningCommand { Start, Pause, Resume, Stop, Reconnect, Refresh, SetMode(Option<String>) }
pub struct MiningHandle { pub snapshots: std::sync::mpsc::Receiver<MiningSnapshot>,
                          pub commands: std::sync::mpsc::Sender<MiningCommand> }
pub fn spawn(config: MiningConfig) -> MiningHandle;
pub struct MiningSnapshot { pub connection: ConnectionState, pub epoch: Option<EpochView>,
                            pub job: Option<JobView>, pub scorer: ScorerView,
                            pub worker: WorkerView, pub shares: SharesView,
                            pub credit: Option<CreditView>, pub ann: AnnView,
                            pub errors: Vec<ErrorView>, pub updated_at: u64 }
```

`MiningSnapshot` is immutable and cheap to clone (Arc for large buffers).
Views carry only display-ready values and no secrets. Submit accepted candidates
through the GPP client; track provisional and final verdicts.

## config

```rust
pub struct Config { pub api_url: String, pub ws_url: String, pub rig_id: Option<String>,
                    pub config_path: PathBuf, pub scorer_path: Option<PathBuf>,
                    pub device: String, pub accounting_mode: Option<String>,
                    pub channel: String, pub update_check: bool }
pub struct Loaded { pub config: Config, pub sources: Sources }
pub fn load(args: &[String], env: &HashMap<String,String>, home: PathBuf) -> Result<Loaded, ConfigError>;
pub fn save(path: &Path, config: &Config) -> Result<(), ConfigError>;
pub struct Credentials { pub rig_id: String }
pub fn read_credentials(path: &Path) -> Result<Option<Credentials>, ConfigError>;
pub fn write_credentials(path: &Path, value: &Credentials) -> Result<(), ConfigError>;
```

Precedence: CLI > env > file > defaults. Credential file mode must be `0600`
on Unix; reject a wider mode instead of silently accepting it.

## update

```rust
pub struct Release { pub version: semver::Version, pub channel: Channel,
                     pub published_at: Option<String>, pub scorer_version: Option<semver::Version>,
                     pub scorer_abi: Option<u32>, pub assets: HashMap<String, Asset> }
pub struct Asset { pub url: String, pub sha256: String, pub size: Option<u64>,
                   pub scorer: Option<ScorerAsset> }
pub enum Channel { Stable, Beta, Nightly }
pub async fn fetch_manifest(url: &str) -> Result<Manifest, UpdateError>;
pub fn select_release(manifest: &Manifest, channel: Channel, current: &semver::Version) -> Option<&Release>;
pub async fn install(release: &Release, platform: &str, prefix: &Path) -> Result<(), UpdateError>;
```

## ui

```rust
pub struct UiConfig { pub api_url: String, pub config_path: PathBuf,
                      pub version: String, pub channel: String }
pub fn run(config: UiConfig, mining: mining::MiningHandle) -> anyhow::Result<()>;
```

The UI owns the OpenTUI app and all widget handles. It polls `mining.snapshots`
on an `app.set_interval`; it never blocks the UI thread on HTTP or scoring.
Routes: Dashboard, Mining, Workers, Payouts, Settings. Icons are Unicode
geometric glyphs. Charts are custom block widgets, not external chart crates.
