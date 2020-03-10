?php

namespace app\service;

use yii;

class NumberService
{
    public function getNumbers(string $productId, int $limit, int $offset): array
    {
        $connection = \Yii::$app->dbSwMaster->createCommand("
            SELECT ab.fiabonent_id as abonent_id, ab.fiabonent_type as number_type, aa.fiapp_profile_id as profile_id, aa.fsnumber as number 
            FROM auth.abonents ab 
            JOIN sw.app_activation aa 
            ON aa.fsaccount_code = RPAD(ab.fiabonent_id::varchar, 32) 
            WHERE aa.finumber_target = 0 
            AND ab.fiproduct_id = :product_id 
            AND ab.fiactive = 1
            LIMIT :limit OFFSET :offset",
            [':product_id' => $productId,':limit' => $limit,':offset' => $offset]);
        return $connection->queryAll();
    }
    public function getCountNumbers(int $productId): int
    {
        $connection = \Yii::$app->dbSwMaster->createCommand("
            SELECT count(*) as total

            FROM auth.abonents ab 
            JOIN sw.app_activation aa 
            ON aa.fsaccount_code = RPAD(ab.fiabonent_id::varchar, 32) 
            WHERE aa.finumber_target = 0 
            AND ab.fiproduct_id = :product_id 
            AND ab.fiactive = 1",
            [':product_id' => $productId]);
        $result = $connection->queryAll();
        return $result[0]['total'];

    }

        /* public function getShema(string $fiPointId): array
         {
             $connection = \Yii::$app->dbSwMaster->createCommand("
                 SELECT c.fipoint_fwd_schema_id as schema_id, c.fipoint_ctx_setting_id as profile_id, fsschema_name as schema_name
                 FROM sw.point_ctx_settings c
                 JOIN sw.point_fwd_schemas f ON c.fipoint_fwd_schema_id = f.fipoint_fwd_schema_id
                 WHERE c.fipoint_fwd_schema_id IS NOT NULL
                 AND f.fishow_at_web <> 2
                 AND c.fipoint_id = :fipoint_id", [':fipoint_id' => $fiPointId]);

             return $connection->queryAll();
         }*/



}


<?php

namespace app\controllers;

use Yii;
use yii\filters\AccessControl;
use yii\web\Controller;
use yii\web\Response;
use yii\filters\VerbFilter;
use app\models\LoginForm;
use app\models\ContactForm;
use app\service\NumberService;
use app\service\GroupService;
use app\service\IntegrationService;
use app\service\StaffService;
use app\service\WidgetService;

class SiteController extends Controller
{

    private $numberService;
    private $integrationService;
    private $groupService;
    private $staffService;
    private $widgetService;


    public function __construct($id, $module, NumberService $NumberService, GroupService  $GroupService, IntegrationService $IntegrationService, StaffService $StaffService, WidgetService $WidgetService, $config = [])
    {
        $this->numberService = $NumberService;
        $this->groupService = $GroupService;
        $this->integrationService = $IntegrationService;
        $this->staffService = $StaffService;
        $this->widgetService = $WidgetService;
        parent::__construct($id, $module, $config);
    }

    /**
     * {@inheritdoc}
     */
    public function behaviors()
    {
        return [
            /*'access' => [
                'class' => AccessControl::className(),
                'only' => ['login', 'index'],
                'rules' => [
                    [
                        'allow' => true,
                        'actions' => ['login'],
                        'roles' => ['?'],
                    ],
                    [
                        'allow' => true,
                        'actions' => ['index'],
                        'roles' => ['@'],
                    ],
                ],
            ],*/
        ];
    }
    /**
     * {@inheritdoc}
     */
    public function actions()
    {
        return [
            'error' => [
                'class' => 'yii\web\ErrorAction',
            ],
            'captcha' => [
                'class' => 'yii\captcha\CaptchaAction',
                'fixedVerifyCode' => YII_ENV_TEST ? 'testme' : null,
            ],
        ];
    }
    /**
     * Displays homepage.
     *
     * @return string
     */
    public function actionIndex()
    {
        try {
            return $this->render('users', [
                'rows' => $this->numberService->getNumbers('300012869',3,0),
                var_dump($this->numberService->getCountNumbers(1))

            ]);
        } catch (\Throwable $e) {
            return $this->render('error', ['error' => $e->getMessage()]);
        }
    }
    /**
     * Login action.
     *
     * @return Response|string
     */
    public function actionLogin()
    {
        if (!Yii::$app->user->isGuest) {
            return $this->goHome();
        }

        $model = new LoginForm();
        if ($model->load(Yii::$app->request->post()) && $model->login()) {
            return $this->goBack();
        }

        $model->password = '';
        return $this->renderAjax('login', [
            'model' => $model,
        ]);
    }
    /**
     * Logout action.
     *
     * @return Response
     */
    public function actionLogout()
    {
        Yii::$app->user->logout();

        return $this->goHome();
    }

}
<div class="users">
    <?php foreach ($rows as $row) { ?>
        <div><?php print $row['abonent_id']?></div>
        <div><?php print $row['number_type']?></div>
        <div><?php print $row['profile_id']?></div>
    <?php } ?>
</div>
<div class="users2">
        <div><?php  echo ['product_id'];?></div>

</div>